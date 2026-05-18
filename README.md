# Tina Booking System — Class Schedule & Appointment App

A mobile-first, WeChat-compatible class scheduling and booking web app built for a private English tutor.
Students open a link, view available slots, and book in one step. The teacher manages the schedule through a password-protected admin view in the same file.

---

## Screenshot

![Booking success confirmation](docs/images/booking-success.png)

---

## Features

### Student Side
- Weekly schedule view with left/right pagination
- Filter slots by course type: KET / PET / FCE / Other
- One-click booking — enter name and phone number only
- Self-service cancellation (blocked within 24 h of class time)
- Monthly mini-calendar at the bottom with dot indicators (available / full)
- Click any calendar day to jump to that week
- Anti-duplicate guard: same phone number can only book once per day

### Teacher Side (password-protected via `?key=YOUR_KEY`)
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

## Tech Stack

| Layer | Technology |
|---|---|
| UI | Vanilla HTML + CSS (single file, no build step) |
| Logic | Vanilla JavaScript (ES6) |
| Storage | `localStorage` (client-side, no server required) |
| Notifications | PushPlus WeChat push API |
| Hosting | Any static host — opened directly in WeChat browser |
| Auth | URL query parameter `?key=` (teacher mode) |

> No framework. No backend. No database. The entire app is one `.html` file.

---

## Access Pattern

```
Student view:  https://your-host/tina.html
Teacher view:  https://your-host/tina.html?key=YOUR_KEY
```

Designed to be opened inside WeChat on mobile. Also works in any desktop browser.

---

## Environment / Configuration

All configuration lives inside the HTML file. Before publishing, replace these values:

| Placeholder | What it replaces |
|---|---|
| `YOUR_TEACHER_KEY` | Teacher admin password (was hardcoded in original) |
| `YOUR_PUSHPLUS_TOKEN` | PushPlus user token for WeChat notifications |
| `TEACHER_NAME` | Teacher's real name shown in the page header |

See [`src_sanitized/README.md`](src_sanitized/README.md) for the full sanitization checklist.

---

## Project Status

| Item | Status |
|---|---|
| Delivered to client | Yes (Feb 2026) |
| Client confirmed working | Yes (screenshot in `docs/images/`) |
| Source in this repo | Pending — see `src_sanitized/` |
| Public-safe | Yes, after token replacement |

---

## Sensitive Data Removed

- Real teacher name → replaced with placeholder
- Teacher admin key → replaced with `YOUR_TEACHER_KEY`
- PushPlus token → replaced with `YOUR_PUSHPLUS_TOKEN`
- Real student phone numbers → not stored in this repo (localStorage only, never uploaded)

---

## Design Specification

Full feature spec (v3): [`docs/feature-spec.pdf`](docs/feature-spec.pdf)

---

## Version History

| Version | Changes |
|---|---|
| v1 | Basic schedule view and booking |
| v2 | Teacher admin panel, booking management |
| v3 | KET/PET/FCE course types, repeat scheduling, mini-calendar, colour tags, statistics panel, WeChat push |

---

## License

MIT — see [LICENSE](LICENSE)
