# Architecture Notes

## Overview

This is a zero-dependency, zero-backend single-file web app. The entire application — HTML structure, CSS styles, JavaScript logic, and data storage — lives in one `.html` file.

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

## Data Model (localStorage)

All data persists in the browser's localStorage under a fixed key (e.g. `tina_slots`).

### Slot object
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

### Course type presets
| Type | Duration | Price |
|---|---|---|
| KET | 90 min | ¥300 |
| PET | 120 min | ¥350 |
| FCE | 120 min | ¥400 |
| Other | custom | custom |

---

## Auth Model

Teacher mode is activated by appending `?key=YOUR_KEY` to the URL.

The key is compared client-side against a hardcoded constant. This is intentionally simple — the app is used by one teacher who knows the link, not a multi-user system.

**Security note for public repo:** the real key value must be replaced with a placeholder before committing. Anyone with the HTML source can read it.

---

## Notification Flow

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

## Rendering Architecture

No virtual DOM, no framework. The render cycle is:

1. Read all slots from localStorage
2. Filter by selected week (currentWeekStart)
3. Filter by selected course type tab (all / KET / PET / FCE)
4. Sort by date + startTime
5. Build HTML string via template literals
6. `innerHTML` inject into `#slot-list`

The mini-calendar at the bottom is rendered separately, scanning all slots to find which dates have availability or are fully booked, then marking each day cell with CSS classes (`has-slots` / `all-booked`).

---

## Deployment

The file is stateless server-side. Any static host works:

- WeChat file transfer (simplest — send the .html directly)
- GitHub Pages
- Vercel / Netlify (drop the file)
- Railway static service
- Local file opened in browser (`file://`)

**Note:** localStorage is per-browser-per-origin. If students open from different devices or the file URL changes, booking state is not shared. For a shared backend, the storage layer would need to be replaced with API calls.

---

## Known Limitations

| Limitation | Impact |
|---|---|
| localStorage only | Bookings exist only in the browser that made them; teacher cannot see all bookings from a different device |
| Client-side auth | Teacher key readable in source; acceptable for single-user private use |
| No server-side validation | Race condition possible if two students book the same slot simultaneously |
| No SMS/email confirmation | Students rely on the on-screen confirmation modal |

These are acceptable trade-offs for a zero-backend personal tutor tool. A v4 upgrade path would add a lightweight backend (e.g. Supabase) for shared persistent storage.
