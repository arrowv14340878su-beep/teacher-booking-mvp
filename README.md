# Tina Booking System — Class Schedule & Appointment App
# Tina 课表预约系统

A mobile-first, WeChat-compatible class scheduling and booking web app built for a private English tutor.
Students open a link, view available slots, and book in one step. The teacher manages the schedule through a password-protected admin view in the same file.

为私人英语家教搭建的移动端课表预约应用，支持在微信内直接使用。学生打开链接，查看可用时段，一步完成预约。老师通过同一文件内的密码保护管理界面管理课表。

---

## Screenshot / 截图

![Booking success confirmation](docs/images/booking-success.png)

---

## Features / 功能列表

### Student Side / 学生端

- Weekly schedule view with left/right pagination
- Filter slots by course type: KET / PET / FCE / Other
- One-click booking — enter name and phone number only
- Self-service cancellation (blocked within 24 h of class time)
- Monthly mini-calendar at the bottom with dot indicators (available / full)
- Click any calendar day to jump to that week
- Anti-duplicate guard: same phone number can only book once per day

---

- 按周显示课表，可左右翻页切换
- 按课程类型筛选时段：KET / PET / FCE / 其他
- 一键预约——只需填写姓名和手机号
- 自助取消预约（上课前 24 小时内不可取消）
- 底部常驻月历，用圆点标记有课日期（可预约 / 已约满）
- 点击月历任意一天，自动跳转至该周课表
- 防重复预约：同一手机号每天只能预约一节课

### Teacher Side (password-protected via `?key=YOUR_KEY`) / 老师端（通过 `?key=YOUR_KEY` 密码保护）

- Add course slots with auto-filled pricing and duration:
  - KET — 90 min, ¥300/session
  - PET — 120 min, ¥350/session
  - FCE — 120 min, ¥400/session
  - Other — custom name, duration, price
- Repeat scheduling: 1 / 2 / 4 / 8 weeks in one action
- Colour-coded type tags per slot (KET blue, PET purple, FCE orange)
- View student booking details (name, phone, course, price)
- Cancel booking (releases the slot) or delete the slot entirely
- Statistics panel: weekly and monthly booking count + estimated revenue
- WeChat push notification on every booking or cancellation (PushPlus)

---

- 添加课程时段，价格和时长自动填入：
  - KET — 90 分钟，¥300/课时
  - PET — 120 分钟，¥350/课时
  - FCE — 120 分钟，¥400/课时
  - 其他 — 自定义名称、时长和价格
- 重复排课：一次操作可选 1 / 2 / 4 / 8 周
- 每个时段显示彩色课程标签（KET 蓝、PET 紫、FCE 橙）
- 查看学生预约详情（姓名、手机号、课程、价格）
- 取消预约（释放时段）或直接删除该时段
- 统计面板：本周 / 本月预约数量及预估收入
- 每次预约或取消时，通过 PushPlus 发送微信实时通知

---

## Tech Stack / 技术栈

| Layer        | Technology                                              |
|--------------|---------------------------------------------------------|
| UI           | Vanilla HTML + CSS (single file, no build step)         |
| Logic        | Vanilla JavaScript (ES6)                                |
| Storage      | `localStorage` (client-side, no server required)        |
| Notifications| PushPlus WeChat push API                                |
| Hosting      | Any static host — opened directly in WeChat browser     |
| Auth         | URL query parameter `?key=` (teacher mode)              |

| 层级   | 技术                                      |
|--------|-------------------------------------------|
| 界面   | 原生 HTML + CSS（单文件，无需构建）       |
| 逻辑   | 原生 JavaScript（ES6）                    |
| 存储   | `localStorage`（客户端，无需服务器）      |
| 通知   | PushPlus 微信推送 API                     |
| 部署   | 任意静态托管——在微信浏览器内直接打开      |
| 鉴权   | URL 参数 `?key=`（老师端模式）            |

> No framework. No backend. No database. The entire app is one `.html` file.

> 无框架，无后端，无数据库。整个应用就是一个 `.html` 文件。

---

## Access Pattern / 访问方式

```
Student view:  https://your-host/tina.html
Teacher view:  https://your-host/tina.html?key=YOUR_KEY
```

Designed to be opened inside WeChat on mobile. Also works in any desktop browser.

设计为在手机微信内打开使用。也兼容桌面浏览器。

---

## Environment / Configuration / 环境配置

All configuration lives inside the HTML file. Before publishing, replace these values:

所有配置均在 HTML 文件内部。发布前请替换以下占位符：

| Placeholder          | What it replaces                                   |
|----------------------|----------------------------------------------------|
| `YOUR_TEACHER_KEY`   | Teacher admin password (was hardcoded in original) |
| `YOUR_PUSHPLUS_TOKEN`| PushPlus user token for WeChat notifications       |
| `TEACHER_NAME`       | Teacher's real name shown in the page header       |

| 占位符               | 替换内容                        |
|----------------------|---------------------------------|
| `YOUR_TEACHER_KEY`   | 老师端管理密码（原文件中硬编码）|
| `YOUR_PUSHPLUS_TOKEN`| PushPlus 微信推送用户 token     |
| `TEACHER_NAME`       | 页面标题中显示的老师真实姓名    |

See [`src_sanitized/README.md`](src_sanitized/README.md) for the full sanitization checklist.

完整脱敏步骤见 [`src_sanitized/README.md`](src_sanitized/README.md)。

---

## Project Status / 项目状态

| Item                      | Status                                    |
|---------------------------|-------------------------------------------|
| Delivered to client       | Yes (Feb 2026)                            |
| Client confirmed working  | Yes (screenshot in `docs/images/`)        |
| Source in this repo       | Pending — see `src_sanitized/`            |
| Public-safe               | Yes, after token replacement              |

| 项目              | 状态                                   |
|-------------------|----------------------------------------|
| 已交付给客户      | 是（2026 年 2 月）                     |
| 客户确认可用      | 是（截图见 `docs/images/`）            |
| 源码已入库        | 待处理——见 `src_sanitized/`            |
| 可公开发布        | 是，替换 token 后即可                  |

---

## Sensitive Data Removed / 已清除的敏感信息

- Real teacher name → replaced with placeholder
- Teacher admin key → replaced with `YOUR_TEACHER_KEY`
- PushPlus token → replaced with `YOUR_PUSHPLUS_TOKEN`
- Real student phone numbers → not stored in this repo (localStorage only, never uploaded)

---

- 老师真实姓名 → 已替换为占位符
- 老师端管理密码 → 已替换为 `YOUR_TEACHER_KEY`
- PushPlus token → 已替换为 `YOUR_PUSHPLUS_TOKEN`
- 学生真实手机号 → 不在本仓库中（仅存于 localStorage，从未上传）

---

## Design Specification / 设计文档

Full feature spec (v3): [`docs/feature-spec.pdf`](docs/feature-spec.pdf)

完整功能说明（v3 版）：[`docs/feature-spec.pdf`](docs/feature-spec.pdf)

---

## Version History / 版本历史

| Version | Changes                                                                                          |
|---------|--------------------------------------------------------------------------------------------------|
| v1      | Basic schedule view and booking                                                                  |
| v2      | Teacher admin panel, booking management                                                          |
| v3      | KET/PET/FCE course types, repeat scheduling, mini-calendar, colour tags, statistics, WeChat push |

| 版本 | 更新内容                                                                    |
|------|-----------------------------------------------------------------------------|
| v1   | 基础课表展示与预约功能                                                      |
| v2   | 老师管理面板，预约管理                                                      |
| v3   | KET/PET/FCE 课程类型、重复排课、月历、彩色标签、统计面板、微信推送         |

---

## License / 许可证

MIT — see [LICENSE](LICENSE)

MIT 协议 — 详见 [LICENSE](LICENSE)
