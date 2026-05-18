# Architecture Notes
# 架构说明

## Overview / 概览

This is a zero-dependency, zero-backend single-file web app. The entire application — HTML structure, CSS styles, JavaScript logic, and data storage — lives in one `.html` file.

这是一个零依赖、无后端的单文件 Web 应用。HTML 结构、CSS 样式、JavaScript 逻辑和数据存储，全部集中在一个 `.html` 文件中。

```
tina.html  (single file, ~1000–1500 lines estimated)
│
├── <style>         CSS (mobile-first, WeChat viewport)
├── <body>          Two views rendered by JS:
│   ├── Student view  (default, no auth)
│   └── Teacher view  (activated by ?key= URL param)
└── <script>        All application logic
    ├── Auth check       reads URLSearchParams for ?key=
    ├── State layer      reads/writes localStorage
    ├── Render engine    builds DOM from slot array
    ├── Booking logic    validate → write → notify
    └── Push notify      fetch() to PushPlus API
```

---

## Data Model (localStorage) / 数据模型（localStorage）

All data persists in the browser's localStorage under a fixed key (e.g. `tina_slots`).

所有数据以固定键名（如 `tina_slots`）持久化存储于浏览器的 localStorage 中。

### Slot object / 时段对象

```json
{
  "id": "uuid-or-timestamp",
  "date": "2026-02-22",
  "startTime": "13:00",
  "endTime": "15:00",
  "type": "FCE",
  "durationMin": 120,
  "priceYuan": 400,
  "booked": true,
  "studentName": "Demo Student",
  "studentPhone": "138XXXXXXXX"
}
```

### Course type presets / 课程类型预设

| Type  | Duration | Price |
|-------|----------|-------|
| KET   | 90 min   | ¥300  |
| PET   | 120 min  | ¥350  |
| FCE   | 120 min  | ¥400  |
| Other | custom   | custom|

| 课程类型 | 时长     | 价格  |
|----------|----------|-------|
| KET      | 90 分钟  | ¥300  |
| PET      | 120 分钟 | ¥350  |
| FCE      | 120 分钟 | ¥400  |
| 其他     | 自定义   | 自定义|

---

## Auth Model / 鉴权模型

Teacher mode is activated by appending `?key=YOUR_KEY` to the URL.

The key is compared client-side against a hardcoded constant. This is intentionally simple — the app is used by one teacher who knows the link, not a multi-user system.

**Security note for public repo:** the real key value must be replaced with a placeholder before committing. Anyone with the HTML source can read it.

---

在 URL 末尾附加 `?key=YOUR_KEY` 即可激活老师管理模式。

密码在客户端与硬编码常量进行比对。这是有意为之的简单设计——该应用供一位知晓链接的老师单独使用，并非多用户系统。

**公开仓库安全说明：** 提交前必须将真实密码替换为占位符。任何拥有 HTML 源码的人都可以直接读取该值。

---

## Notification Flow / 通知流程

```
Student submits booking
        │
        ▼
localStorage.setItem(...)   ← data saved locally
        │
        ▼
fetch("https://www.pushplus.plus/send", {
  method: "POST",
  body: JSON.stringify({
    token: "YOUR_PUSHPLUS_TOKEN",
    title: "新预约通知",
    content: "学生姓名 + 课程 + 时间"
  })
})
        │
        ▼
Teacher receives WeChat message immediately
```

**Security note for public repo:** the real PushPlus token must be replaced with a placeholder before committing. The token is equivalent to a private key for the teacher's WeChat notification channel.

---

学生提交预约后，数据先写入本地 localStorage，随后通过 `fetch()` 向 PushPlus 发送推送请求，老师的微信会立即收到通知。

**公开仓库安全说明：** 提交前必须将真实 PushPlus token 替换为占位符。该 token 相当于老师微信通知渠道的私钥。

---

## Rendering Architecture / 渲染架构

No virtual DOM, no framework. The render cycle is:

1. Read all slots from localStorage
2. Filter by selected week (currentWeekStart)
3. Filter by selected course type tab (all / KET / PET / FCE)
4. Sort by date + startTime
5. Build HTML string via template literals
6. `innerHTML` inject into `#slot-list`

The mini-calendar at the bottom is rendered separately, scanning all slots to find which dates have availability or are fully booked, then marking each day cell with CSS classes (`has-slots` / `all-booked`).

---

无虚拟 DOM，无框架。渲染流程如下：

1. 从 localStorage 读取全部时段数据
2. 按当前选中周（currentWeekStart）过滤
3. 按课程类型标签（全部 / KET / PET / FCE）过滤
4. 按日期 + 开始时间排序
5. 通过模板字符串构建 HTML 字符串
6. 以 `innerHTML` 注入 `#slot-list` 容器

底部月历单独渲染：遍历所有时段，判断哪些日期有可预约时段或已全部约满，再给对应日期格子添加 CSS 类（`has-slots` / `all-booked`）。

---

## Deployment / 部署方式

The file is stateless server-side. Any static host works:

- WeChat file transfer (simplest — send the .html directly)
- GitHub Pages
- Vercel / Netlify (drop the file)
- Railway static service
- Local file opened in browser (`file://`)

**Note:** localStorage is per-browser-per-origin. If students open from different devices or the file URL changes, booking state is not shared. For a shared backend, the storage layer would need to be replaced with API calls.

---

文件在服务端无状态，任意静态托管方式均可：

- 微信直接发送 .html 文件（最简单）
- GitHub Pages
- Vercel / Netlify（拖入文件即可）
- Railway 静态服务
- 本地用浏览器直接打开（`file://`）

**注意：** localStorage 以浏览器和来源为单位独立存储。如果学生从不同设备打开，或文件 URL 发生变化，预约数据将不互通。若需多端共享数据，存储层需替换为 API 调用接入后端。

---

## Known Limitations / 已知局限

| Limitation                  | Impact                                                                                  |
|-----------------------------|-----------------------------------------------------------------------------------------|
| localStorage only           | Bookings exist only in the browser that made them; teacher cannot see all bookings from a different device |
| Client-side auth            | Teacher key readable in source; acceptable for single-user private use                  |
| No server-side validation   | Race condition possible if two students book the same slot simultaneously                |
| No SMS/email confirmation   | Students rely on the on-screen confirmation modal                                       |

| 局限                   | 影响                                                           |
|------------------------|----------------------------------------------------------------|
| 仅使用 localStorage    | 预约数据只存在于发起预约的浏览器中；老师在其他设备上无法查看  |
| 客户端鉴权             | 管理密码可从源码读取；对单用户私用场景可接受                  |
| 无服务端校验           | 两名学生同时预约同一时段时存在竞争条件                        |
| 无短信 / 邮件确认      | 学生仅依赖页面上的预约成功弹窗确认                            |

These are acceptable trade-offs for a zero-backend personal tutor tool. A v4 upgrade path would add a lightweight backend (e.g. Supabase) for shared persistent storage.

以上均为零后端个人家教工具的合理取舍。若升级至 v4，可引入轻量后端（如 Supabase）实现多端共享的持久化存储。
