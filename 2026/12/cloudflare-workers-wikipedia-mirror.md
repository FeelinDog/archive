---
title: "基于 Cloudflare Workers 的维基百科镜像实现"
description: "介绍基于 Cloudflare Workers 的维基百科镜像服务实现，涵盖反向代理、HTMLRewriter 流式改写、桌面与移动视图适配、分层缓存、D1 邀请码注册、PBKDF2 密码存储、会话校验及成本控制，并总结跳转死循环与 304 误判等常见问题的解决方案。"
date: 2026-12-09T01:20:50.566Z
updated: 2026-12-28T02:59:14.323Z
author: "杖雍皓"
authors: ["杖雍皓"]
category: "技术"
tags: "边缘缓存, 反向代理, 维基百科, Serverless, Cloudflare Workers"
canonical: "https://feelindog.cn/news/cloudflare-workers-wikipedia-mirror"
contentType: "original"
aiAssisted: false
sources: []
---

# 基于 Cloudflare Workers 的维基百科镜像实现

> 文章详解一个运行在 Cloudflare 边缘网络上的维基百科镜像服务：用 Workers 做反向代理、HTMLRewriter 流式改写页面链接与资源、Cache API 分层缓存，D1 存储账号与邀请码，PBKDF2 存储密码，并总结移动视图适配、跳转死循环、304 误判等典型问题及解决方法。

> **摘要**：本文介绍“无需代理的维基百科”镜像服务的技术实现。服务完全运行在 Cloudflare 边缘网络上，用 Workers 做反向代理，用 HTMLRewriter 流式改写页面，用 D1 做账号数据库，用 Cache API 做分层缓存。整套方案没有自建服务器。文章依次讲解请求链路、桌面版和移动版视图适配、缓存策略、邀请码注册、密码安全、会话校验、前端体验和成本控制，并总结开发中遇到的典型问题和解决方法。
>
> **关键词**：Cloudflare Workers、反向代理、HTMLRewriter、Cloudflare D1、边缘缓存、维基百科镜像、PBKDF2、Serverless

***

## 一、项目背景与设计目标

维基百科是全球最大的协作式百科全书，内容以 CC BY-SA 等开放许可发布。很多中文读者在学习和研究时都会用到它，但不少人日常访问并不方便。



“无需代理的维基百科”就是为此做的：**用户不用在本地装任何软件、不用改网络设置，打开浏览器就能正常浏览中文维基百科。**



设计时定了五个目标：

| 目标     | 说明                         |
| ------ | -------------------------- |
| 零运维    | 不自建服务器，全部用 Serverless 托管服务 |
| 体验接近原站 | 页面样式、交互、搜索和原站一致，桌面版和移动版都能用 |
| 快速     | 尽量走边缘缓存，减少回源               |
| 可控     | 有账号体系，能防止批量注册和滥用           |
| 低成本    | 控制数据库读写和请求量，月成本可以预估        |

***

## 二、整体架构

### 2.1 技术选型

| 组件   | 选用                    | 作用                   |
| ---- | --------------------- | -------------------- |
| 计算   | Cloudflare Workers    | 请求路由、反向代理、HTML 改写、鉴权 |
| 数据库  | Cloudflare D1（SQLite） | 用户、会话、邀请码等数据         |
| 缓存   | Workers Cache API     | 页面和静态资源的边缘缓存         |
| 定时任务 | Cron Triggers         | 清理过期会话、过期数据          |
| 静态资源 | Cloudflare R2         | 背景图、前端脚本等自有资源        |

### 2.2 请求链路

```
浏览器
  │
  ▼
入口站（介绍页与导航）
  │
  ▼
Cloudflare 边缘节点 ── Worker
  ├─ /__auth__/*      → 登录、注册、账号接口
  ├─ 静态资源          → Cache API 命中则直接返回
  ├─ 页面请求          → 校验会话 → 读边缘缓存 → 回源 → HTMLRewriter 改写 → 返回
  └─ /__proxy__/*     → 代理维基媒体的图片等跨域资源
  │
  ▼
维基百科源站
```

Worker 里的处理顺序是：**先判断请求类型，再决定要不要鉴权，最后决定走缓存还是回源**。这样能保证每一步只做必要的工作。

***

## 三、反向代理与 HTML 流式改写

### 3.1 为什么用 HTMLRewriter

镜像站的核心问题是：**页面里所有指向源站的链接、图片、样式、脚本，都要改成指向镜像站。**



如果把整个 HTML 读进内存再用正则替换，大页面会占很多内存，首字节时间也会变长。Cloudflare 的 `HTMLRewriter` 是**流式**解析器，一边接收上游内容一边改写一边输出，内存占用基本固定，浏览器也能更早开始渲染。

### 3.2 改写规则

```js
function createHTMLRewriter(isMobile) {
  return new HTMLRewriter()
    .on('head',   new HeadEnhancer(isMobile))         // 注入元信息与前端脚本
    .on('a',      new AttrRewriter('href', isMobile))
    .on('link',   new AttrRewriter('href', isMobile))
    .on('script', new AttrRewriter('src', isMobile))
    .on('img',    new AttrRewriter('src', isMobile))
    .on('img',    new AttrRewriter('srcset', isMobile))
    .on('source', new AttrRewriter('srcset', isMobile))
    .on('form',   new AttrRewriter('action', isMobile))
    .on('*',      new StyleAttrRewriter(isMobile));   // 行内 style 中的 url()
}
```

URL 映射规则：

* 源站的 `/wiki/*`、`/w/*` → 映射为镜像站的同名路径
* `*.wikimedia.org`（图片、媒体）→ 映射为 `/__proxy__/<host>/<path>`
* `srcset` 要按逗号拆开，分别改写每个候选地址，保留后面的 `1.5x`、`2x` 描述符

### 3.3 一个容易踩的坑：查询串不能重新编码

维基百科的样式和脚本由 `load.php` 统一输出，参数里用 `|` 连接多个模块：

```
/w/load.php?lang=zh&modules=ext.cite.styles|site.styles&only=styles
```

如果用 `URL.searchParams.set()` 往这个地址追加参数，整个查询串会被**重新编码**，`|` 变成 `%7C`，结果样式就加载不出来。正确做法是**直接拼接原始字符串**：

```js
// ✅ 保持原始查询串不变，只在末尾追加
return `${base}${u.pathname}${u.search ? u.search + '&' : '?'}__v=${isMobile ? 'm' : 'd'}`;
```

***

## 四、桌面版与移动版视图适配

### 4.1 移动域名的变化

维基百科以前用独立的移动域名（`zh.m.wikipedia.org`）提供移动版。实际测试发现，**这个移动域名会 301 跳转到主域名**，移动版改由主域名配合参数来提供。



所以移动视图的回源方式改成：请求主域名，同时带上官方的移动视图开关。

```js
// 移动视图：主域名 + 官方参数
if (isMobile) {
  targetUrl += (targetUrl.includes('?') ? '&' : '?') + 'useformat=mobile';
  headers.set('Cookie', 'mf_useformat=true');
  headers.set('User-Agent', MOBILE_UA);
}
```

### 4.2 用户手动切换视图

切换参数和维基百科官方保持一致：

* `?mobileaction=toggle_view_mobile` → 切到移动版
* `?mobileaction=toggle_view_desktop` → 切到桌面版

用户切换后，Worker 写入一个偏好 Cookie，有效期一年，然后 302 跳回原页面并去掉这个参数。视图的判断优先级是：**用户手动选择 > 设备自动识别**。

### 4.3 两个和跳转有关的坑

**坑一：同一页面的跳转形成死循环**



源站有时会返回一个跳转，目标其实还是当前页面（编码写法不同、繁简变体或者域名不同）。如果直接把跳转转给浏览器，浏览器会一直来回跳。



解决办法：**把跳转目标和当前地址做规范化比较**。

* 目标是另一个页面（比如重定向页）：让浏览器跳，地址栏显示正确。
* 目标还是同一个页面：由服务端跟随跳转，直接返回最终内容。

```js
const norm = (x) => { const u = new URL(x, base); return decodeURIComponent(u.pathname) + u.search; };
if (norm(loc) !== norm(request.url)) {
  return Response.redirect(loc, 302);                 // 真正的页面跳转
}
fetched = await fetch(targetUrl, { redirect: 'follow' }); // 同页跳转：服务端跟随
```

**坑二：把 304 当成了跳转**

浏览器刷新时会带上 `If-None-Match` 这类条件请求头。如果原样转发给源站，源站会返回 **304 Not Modified**（没有内容）。304 正好在 300～399 范围内，用 `status >= 300 && status < 400` 判断“是不是跳转”就会出错。现象是**刷新一次正常、再刷新一次报错，交替出现**。



处理方法有三点：

1. 回源时去掉条件请求头：

```js
const skip = ['if-none-match', 'if-modified-since', 'if-match',
              'if-unmodified-since', 'if-range', 'range'];
```

2. 只把 `301 / 302 / 303 / 307 / 308` 当作跳转。
3. 返回给浏览器的 HTML 不带 `ETag` 和 `Last-Modified`。

***

## 五、分层缓存策略

### 5.1 缓存分层

| 内容               | 边缘缓存            | 浏览器缓存                    | 说明            |
| ---------------- | --------------- | ------------------------ | ------------- |
| HTML 页面          | 30 分钟           | 不缓存（`private, no-cache`） | 每次打开都实时校验登录状态 |
| `load.php` 样式和脚本 | 30 天            | 跟随边缘                     | 按视图分别缓存       |
| 图片、字体等静态资源       | 1 年，`immutable` | 1 年                      | 内容基本不会变       |

HTML **只缓存在边缘、不缓存在浏览器**，有两个好处：

* 用户反复打开同一个页面时，不需要回源，速度快。
* 浏览器每次都会经过 Worker，账号状态变化（比如修改密码）能立即生效。

### 5.2 缓存键要区分视图

同一个地址，桌面版和移动版的 HTML、CSS 完全不同。如果缓存键不区分，手机用户就可能拿到桌面版样式，页面布局会乱掉。

```js
const cacheKey = new Request(`${target}${target.includes('?') ? '&' : '?'}__v=${isMobile ? 'm' : 'd'}_v5`);
```

缓存键里还带了一个版本号（`_v5`）。改动缓存逻辑后只要升级版本号，旧缓存就自然失效，**不需要手动清理**。

### 5.3 只缓存“确实成功”的结果

上游偶尔会出错。如果把错误结果也缓存一年，样式就会“永久”加载失败。所以写入缓存前要先检查：

```js
const looksBroken = len === 0 ||
  (url.pathname.startsWith('/w/load.php') && contentType.includes('text/html'));
const ok = fetched.status === 200 && !looksBroken;
if (fetched.status >= 500) fetched = await doFetch();   // 5xx 立即重试一次
if (ok) cache.put(cacheKey, resp.clone());
```

另外在页面里注入了一小段兜底脚本：如果检测到某个样式表加载失败，或者加载后规则为空，就自动加一个时间戳参数重新加载一次，避免网络抖动导致页面没有样式。

***

## 六、账号体系：邀请码注册与会话管理

### 6.1 为什么改用邀请码

早期的注册方式是邮箱验证。用户多了以后，遇到两个问题：

1. 每注册一个人就要发一封邮件，**邮件服务的免费额度很快用完**；
2. 临时邮箱可以绕过验证，挡不住批量注册。

改成邀请码以后：

* 注册时不再发邮件；
* 邀请码由管理员发放，可以控制谁能注册；
* 一个码可以设置“可用 N 次”和有效期，方便批量发放。

### 6.2 表结构

```sql
CREATE TABLE invite_codes (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  code        TEXT NOT NULL UNIQUE,
  created_at  TEXT NOT NULL,
  expires_at  TEXT,                          -- NULL 表示永久
  max_uses    INTEGER NOT NULL DEFAULT 1,
  used_count  INTEGER NOT NULL DEFAULT 0,
  status      TEXT NOT NULL DEFAULT 'unused' -- unused / used / revoked
);
```

所有时间都存成固定格式的北京时间 ISO 字符串，比如 `2026-12-08T14:12:00.000+08:00`。这样判断是否过期时可以**直接比较字符串**，而且能用上索引。

### 6.3 两步注册与原子占用

注册分两步：**① 验证邀请码 → ② 填写账号信息**。

* 第一步只检查码是否可用，**不占用次数**；
* 第二步提交时**重新校验一次**，并用一条 SQL 原子地占用次数，防止有人跳过第一步直接提交第二步。

```sql
UPDATE invite_codes
SET used_count = used_count + 1,
    status = CASE WHEN used_count + 1 >= max_uses THEN 'used' ELSE 'unused' END
WHERE code = ? AND status = 'unused' AND used_count < max_uses
  AND (expires_at IS NULL OR expires_at > ?);
```

判断 `meta.changes === 1` 就知道是否占用成功。两个人同时抢一个码的最后一次时，**只有一个人能成功**，不需要事务，也不需要加锁。如果占用后建账号失败，就把这次占用退回去。

邀请码只用大写字母和数字，输入时自动转成大写。同一个 IP 连续输错多次会被临时锁定。6 位字母数字组合大约有 21 亿种，再加上错误次数限制，基本不可能被暴力猜中。

### 6.4 会话校验：兼顾实时性和数据库读取量

D1 按“扫描的行数”计费。如果每个资源请求都查一次会话，一个页面带出几十个请求，读取量会很大。方案是**按请求类型区分**：

| 请求类型          | 校验方式                  |
| ------------- | --------------------- |
| 页面（HTML）、账号接口 | 每次都实时查库（按主键查，只读约 2 行） |
| 图片、样式、脚本等子资源  | 同一会话 60 秒内复用上次的结果     |

账号状态发生变化（比如修改密码）时，会在同一个批次里**删除这个用户的所有会话**。用户下一次打开页面就会被要求重新登录，实时性和读取量都兼顾到了。

***

## 七、密码存储：PBKDF2 与无感迁移

### 7.1 存储格式

密码用 PBKDF2-SHA256 派生，**每个用户有独立的随机盐**：

```text
pbkdf2$<迭代次数>$<盐(hex)>$<派生值(hex)>
```

```js
async function hashPassword(pwd) {
  const salt = crypto.getRandomValues(new Uint8Array(16));
  const key  = await crypto.subtle.importKey('raw', new TextEncoder().encode(pwd), 'PBKDF2', false, ['deriveBits']);
  const bits = await crypto.subtle.deriveBits({ name: 'PBKDF2', hash: 'SHA-256', salt, iterations: ITER }, key, 256);
  return `pbkdf2$${ITER}$${hex(salt)}$${hex(bits)}`;
}
```

把迭代次数写进存储格式，以后想提高强度，只要改常量就行，旧密码仍然能正常校验。

### 7.2 老用户无感迁移

已有用户的密码是旧格式。强制所有人重置密码体验太差，所以采用**登录时渐进迁移**：

1. 校验时先识别存储格式；
2. 如果是旧格式且校验通过，就用同一个明文密码生成新格式的哈希，在本次登录的批量写入里一起更新；
3. 用户什么都感觉不到，每个人登录一次就完成了迁移。

比较哈希时用**常量时间比较**，避免通过响应时间差推测出哈希值：

```js
function safeEqual(a, b) {
  if (a.length !== b.length) return false;
  let r = 0;
  for (let i = 0; i < a.length; i++) r |= a.charCodeAt(i) ^ b.charCodeAt(i);
  return r === 0;
}
```

***

## 八、前端体验优化

### 8.1 响应式的登录注册页

* **桌面端（≥ 1024px）**：左右分栏，左边是表单，在屏幕中垂直居中；右边是背景图，铺满剩余区域；
* **移动端**：背景图铺满全屏，表单放在从底部升起的“抽屉”里，并适配 `env(safe-area-inset-bottom)`；
* **字体**：只用系统字体栈（SF Pro、苹方、微软雅黑），**不加载任何网络字体**，国内访问也不会因为字体变慢；
* **深色模式**：所有颜色都用 CSS 变量，Logo 用 `<picture>` 根据 `prefers-color-scheme` 自动切换，不需要 JS。

```css
font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", "PingFang SC",
             "Hiragino Sans GB", "Microsoft YaHei", "Helvetica Neue", Arial, sans-serif;
```

### 8.2 六格邀请码输入

* 输入一位后自动跳到下一格，退格回到上一格，方向键可以切换格子；
* 拦截 `paste` 事件，过滤掉非法字符后依次填入，**支持一次粘贴整个码**；
* 用 `grid-template-columns: repeat(6, 1fr)` 加 `aspect-ratio`，屏幕再窄也不会溢出；
* 6 格填满后自动提交，提交按钮会防止重复点击。

### 8.3 首次进入的过渡页与进度条

新用户第一次打开首页时，边缘节点还没有缓存，需要回源、改写，还要加载大量样式和脚本，会比较慢。所以登录或注册成功后，**先立即返回一个轻量的过渡页**：

1. 页面上显示进度条和当前阶段（连接、加载内容、加载样式……）；
2. 后台用 `fetch` 预取首页和主要样式表，顺便把它们写进边缘缓存；
3. 预取完成后自动跳转，这时页面基本直接从缓存打开；
4. 设了超时兜底，最长 12 秒就会自动进入。

在维基页面里点站内链接时，顶部也会显示一条细进度条，避免用户觉得“点了没反应”。

### 8.4 可拖动的账号挂件

登录后，页面上会出现一个账号按钮，用来查看账号信息、修改密码和切换视图。

* **样式隔离**：挂件放在 **Shadow DOM** 里，维基页面的 CSS 和它互不影响；
* **不影响页面缓存**：HTML 里只注入一段所有用户都相同的脚本，用户信息由脚本另外请求一个 `no-store` 接口获取，避免把 A 的信息缓存后显示给 B；
* **拖动交互**：基于 Pointer Events，鼠标和触屏都能用。移动不到 6px 算点击，超过算拖动。移动端松手后会自动贴到左边或右边；
* **记住位置**：位置按“距离边缘的距离 + 纵向比例”存到 `localStorage`，屏幕旋转或窗口缩放后仍然在合理的位置；
* **面板自动定位**：按钮在屏幕上半部分就向下展开，在下半部分就向上展开，左右也会自动对齐，不会超出屏幕。

***

## 九、性能与成本控制

### 9.1 减少数据库读写

| 做法                          | 效果           |
| --------------------------- | ------------ |
| 请求计数先在内存里累加，再批量写入           | 不用每个请求都写一次库  |
| 超限状态用 Cache API 判断          | 命中时完全不访问 D1  |
| 登录时多个写操作合并成一次 `DB.batch()`  | 减少数据库往返次数    |
| 查询只取需要的字段，不用 `SELECT *`     | 减少传输和解析      |
| 统计查询用字符串范围比较，不在 SQL 里调用日期函数 | 能用上索引，避免全表扫描 |

### 9.2 索引设计

```sql
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_email    ON users(email);
CREATE INDEX idx_users_created  ON users(created_at);
CREATE INDEX idx_sessions_user  ON sessions(user_id);
CREATE INDEX idx_sessions_exp   ON sessions(expires_at);
CREATE INDEX idx_invite_status  ON invite_codes(status);
```

### 9.3 定时清理

用 Cron Trigger 每天凌晨清理一次：过期的会话、过期的错误计数、旧的统计数据。表保持精简，查询也就一直很快。

```js
export default {
  async scheduled(event, env, ctx) {
    const now = chinaISO(Date.now());
    ctx.waitUntil(env.DB.batch([
      env.DB.prepare('DELETE FROM sessions WHERE expires_at < ?').bind(now),
      // ……其他清理任务
    ]));
  },
  async fetch(request, env, ctx) { /* … */ }
};
```

***

## 十、常见问题与解决方案汇总

| 现象          | 原因                    | 解决方法                      |
| ----------- | --------------------- | ------------------------- |
| 页面只有文字、没有样式 | `load.php` 的查询串被重新编码  | 拼接原始字符串，不用 `searchParams` |
| 手机上样式错乱     | 缓存键没有区分桌面版和移动版        | 缓存键和资源地址都带上视图标记           |
| 样式“永久”加载失败  | 上游的错误响应被长期缓存          | 只缓存 200 且内容有效的响应，出错时重试    |
| 重定向次数过多     | 同一页面的跳转被转给了浏览器        | 规范化比较后，由服务端跟随跳转           |
| 刷新时一次好一次坏   | 条件请求导致源站返回 304，被误判为跳转 | 去掉条件请求头，只识别真正的跳转状态码       |
| 移动端显示成桌面版   | 移动域名已经停用              | 请求主域名，配合官方的移动视图参数         |
| 注册时重复提交     | 用户连续点击                | 前端禁用按钮，后端识别重复提交           |
| 数据库读取量过高    | 每个请求都查库，统计查询全表扫描      | 按请求类型区分校验方式，加索引，加缓存       |

***

## 十一、如何使用

1. 打开官方入口：**https://wikipedia.zyhorg.cn/**
2. 从入口页进入维基百科镜像服务，用邀请码注册账号；
3. 获取邀请码有两种方式：
   * 加入 QQ 群 **2158058819**，进群后 @群主 获取；
   * 发邮件到 **wikipedia@zyhorg.cn**，写明称呼和访问目的。
4. 注册成功后会自动登录，不需要安装任何软件，也不需要配置网络代理。

本服务**完全免费**，只接受自愿赞助。凡是以本服务名义收费的，都不是我们，谨防上当受骗。

***

## 十二、常见问题（FAQ）

**Q1：使用这个服务需要安装软件或者配置代理吗？**

&#xA;不需要。用浏览器打开入口页，注册登录后就可以直接浏览。



**Q2：和维基百科原站有什么区别？**

&#xA;页面内容、样式和搜索都和原站一致，支持桌面版和移动版切换。服务本身只做访问加速和页面适配，不修改词条内容。



**Q3：为什么要用邀请码注册？**

&#xA;为了控制邮件发送成本（注册人太多了，站长没钱升级服务😭），同时防止批量注册和滥用，让服务长期稳定运行。



**Q4：手机上能用吗？**

&#xA;可以。手机默认显示维基百科的移动版界面，也可以在账号菜单里切换到桌面版。



**Q5：密码安全吗？**

&#xA;密码用 PBKDF2 加随机盐的方式存储，服务端不保存明文。比较密码时用常量时间比较。修改密码后，其他设备上的登录会立即失效。



**Q6：整套服务部署在哪里？**

&#xA;完全运行在 Cloudflare 的边缘网络上（Workers、D1、Cache API），没有自建服务器。

***

## 十三、结语

这个项目让我对 Serverless 和边缘计算有了更深的体会：**写功能本身往往不难，难的是缓存一致性、跳转、并发、成本这些平时看不见的细节。** 前面列的每一个问题，都是在真实用户访问中发现、定位、再修复的。



维基百科凝聚了全世界志愿者的知识与心血。我们希望通过这个小小的技术项目，让更多人能更方便地获取知识。



**海纳百川，有容乃大。知识，从此刻开始不再有国界。**



👉 立即体验：**https://wikipedia.zyhorg.cn/**

***

> *本文由拂菻 Feelin 发布，转载请注明出处。*
