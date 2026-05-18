# src_sanitized — Source Code Placeholder
# src_sanitized — 源码占位说明

The original Tina booking system was delivered as a single `.html` file directly to the client via WeChat.
The file is not stored in this repository yet because it was not saved locally at delivery time.

原始 Tina 预约系统以单个 `.html` 文件的形式通过微信直接交付给客户。由于交付时未在本地留存，该文件目前尚未入库。

---

## How to add the source / 如何添加源码

1. Recover the original `tina.html` (check WeChat chat history with the client, or request the file back)
2. Open it in a text editor
3. Apply all sanitization steps below
4. Save the result as `src_sanitized/tina.html`
5. Do NOT commit the original file anywhere

---

1. 找回原始 `tina.html`（检查与客户的微信聊天记录，或向客户索回文件）
2. 用文本编辑器打开
3. 按照下方脱敏步骤逐项处理
4. 将处理结果保存为 `src_sanitized/tina.html`
5. 切勿将原始文件提交至任何仓库

---

## Sanitization Checklist / 脱敏清单

Work through this before committing the source file.

提交源文件前，请逐项完成以下检查。

### Secrets — MUST replace / 密钥 — 必须替换

- [ ] **Teacher admin key / 老师端管理密码**
  - Search for the string that `?key=` is compared against
  - Replace the real value with `YOUR_TEACHER_KEY`
  - Example: `if (key === 'YOUR_TEACHER_KEY')`

  ---

  - 搜索与 `?key=` 进行比对的字符串
  - 将真实值替换为 `YOUR_TEACHER_KEY`
  - 示例：`if (key === 'YOUR_TEACHER_KEY')`

- [ ] **PushPlus token / PushPlus 推送 token**
  - Search for `token:` near the `pushplus.plus/send` fetch call
  - Replace the real token string with `YOUR_PUSHPLUS_TOKEN`
  - Example: `token: 'YOUR_PUSHPLUS_TOKEN'`

  ---

  - 搜索 `pushplus.plus/send` 请求附近的 `token:` 字段
  - 将真实 token 替换为 `YOUR_PUSHPLUS_TOKEN`
  - 示例：`token: 'YOUR_PUSHPLUS_TOKEN'`

### PII — MUST remove / 个人信息 — 必须清除

- [ ] **Teacher real name in page title / header / 页面标题或头部中的老师真实姓名**
  - The original shows the teacher's full Chinese name
  - Replace with `Demo Teacher` or keep as `Tina` (nickname only, safe)
  - Example: `<title>Tina's Class Schedule</title>`

  ---

  - 原文件中显示了老师的完整中文姓名
  - 替换为 `Demo Teacher`，或保留 `Tina`（仅昵称，可公开）
  - 示例：`<title>Tina's Class Schedule</title>`

- [ ] **Any hardcoded student records / 任何硬编码的学生记录**（unlikely — data is localStorage-only, but check / 可能性低，但仍需确认）
  - Search for any phone number patterns: `1[3-9]\d{9}`
  - Search for any name strings that look like real people

  ---

  - 搜索手机号格式：`1[3-9]\d{9}`
  - 搜索看起来像真实姓名的字符串

### Live endpoints — SHOULD replace / 线上地址 — 建议替换

- [ ] **Any Railway / Vercel / custom domain URL hardcoded in the JS / JS 中硬编码的线上域名**
  - Replace with `https://your-deployed-url.example.com`
  - 替换为 `https://your-deployed-url.example.com`

### Demo mode — RECOMMENDED / 演示模式 — 建议添加

- [ ] Add a seed function that loads `sample_data/demo_slots.json` into localStorage
  on first run (when localStorage is empty), so reviewers can see the UI populated
  without having to manually add slots.

  ---

  - 添加一个初始化函数，在 localStorage 为空时自动加载 `sample_data/demo_slots.json`，
    方便审阅者无需手动添加数据即可看到完整界面。

---

## After sanitization / 脱敏完成后

Run a final check:

运行最终检查：

```
grep -i "pushplus\|token\|key\|password\|phone\|谢桂娜" tina.html
```

Any real values still present will appear. Clear them before committing.

若仍有真实值残留，会在结果中显示。提交前务必清除。

---

## Expected file / 预期文件

`src_sanitized/tina.html` — approximately 800–1500 lines, single self-contained file.

`src_sanitized/tina.html` — 预计 800–1500 行，单个独立文件。
