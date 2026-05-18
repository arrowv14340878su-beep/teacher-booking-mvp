# src_sanitized — Source Code Placeholder

The original Tina booking system was delivered as a single `.html` file directly to the client via WeChat.
The file is not stored in this repository yet because it was not saved locally at delivery time.

## How to add the source

1. Recover the original `tina.html` (check WeChat chat history with the client, or request the file back)
2. Open it in a text editor
3. Apply all sanitization steps below
4. Save the result as `src_sanitized/tina.html`
5. Do NOT commit the original file anywhere

---

## Sanitization Checklist

Work through this before committing the source file.

### Secrets — MUST replace

- [ ] **Teacher admin key**
  - Search for the string that `?key=` is compared against
  - Replace the real value with `YOUR_TEACHER_KEY`
  - Example: `if (key === 'YOUR_TEACHER_KEY')`

- [ ] **PushPlus token**
  - Search for `token:` near the `pushplus.plus/send` fetch call
  - Replace the real token string with `YOUR_PUSHPLUS_TOKEN`
  - Example: `token: 'YOUR_PUSHPLUS_TOKEN'`

### PII — MUST remove

- [ ] **Teacher real name in page title / header**
  - The original shows the teacher's full Chinese name
  - Replace with `Demo Teacher` or keep as `Tina` (nickname only, safe)
  - Example: `<title>Tina's Class Schedule</title>`

- [ ] **Any hardcoded student records** (unlikely — data is localStorage-only, but check)
  - Search for any phone number patterns: `1[3-9]\d{9}`
  - Search for any name strings that look like real people

### Live endpoints — SHOULD replace

- [ ] **Any Railway / Vercel / custom domain URL** hardcoded in the JS
  - Replace with `https://your-deployed-url.example.com`

### Demo mode — RECOMMENDED

- [ ] Add a seed function that loads `sample_data/demo_slots.json` into localStorage
  on first run (when localStorage is empty), so reviewers can see the UI populated
  without having to manually add slots.

---

## After sanitization

Run a final check:
```
grep -i "pushplus\|token\|key\|password\|phone\|谢桂娜" tina.html
```
Any real values still present will appear. Clear them before committing.

---

## Expected file

`src_sanitized/tina.html` — approximately 800–1500 lines, single self-contained file.
