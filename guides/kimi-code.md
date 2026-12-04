---
title: Kimi Code
---

[← หน้าแรก](../index.md)

# Kimi Code

ใช้ **Kimi Code** (CLI ของ Moonshot) กับแพ็กเกจ Kimi Code ที่คุณสมัครไว้ แทนการใช้ API key
Kimi เป็นผู้คิดและวางแผน ส่วน KODRA เป็นผู้แก้ไฟล์และรันคำสั่ง การแก้ไฟล์และคำสั่งในเทอร์มินัลจึงยังต้องผ่าน
การอนุมัติของคุณเหมือนแชตปกติ

ใช้ได้ทั้ง **KODRA Desktop** และ **เวอร์ชันเว็บ** (ฟีเจอร์ทดลอง)

## เริ่มใช้งาน

1. ไปที่ **ตั้งค่า (Settings) → AI → Kimi Code**
2. เปิด **ใช้ Kimi Code ในตัวเลือกโมเดล**
3. **Desktop:** ถ้าขึ้น "ยังไม่ได้ติดตั้ง Kimi Code CLI" ให้ติดตั้งด้วยคำสั่งใดคำสั่งหนึ่งในเทอร์มินัล
   (กดคัดลอกจากหน้าตั้งค่าได้) แล้วกด **รีเฟรชสถานะ**

   ```sh
   # macOS / Linux
   curl -fsSL https://code.kimi.com/kimi-code/install.sh | bash
   # Windows (PowerShell)
   irm https://code.kimi.com/kimi-code/install.ps1 | iex
   # หรือผ่าน npm
   npm install -g @moonshot-ai/kimi-code
   ```

   ต้องเป็นเวอร์ชัน **2.8.1 ขึ้นไป**

   **เวอร์ชันเว็บ:** CLI ติดตั้งบนเซิร์ฟเวอร์ไว้แล้ว ถ้าขึ้น "เซิร์ฟเวอร์นี้ยังไม่ได้ติดตั้ง Kimi Code"
   ให้แจ้งผู้ดูแลระบบ
4. เลือก **ภูมิภาคของบัญชี Kimi** (ปล่อยเป็น **อัตโนมัติ** ได้ หรือเลือก **บัญชี kimi.com** /
   **บัญชี kimi.ai** ให้ตรงกับที่สมัคร)
5. กด **เข้าสู่ระบบ Kimi Code** → กด **เปิดหน้าเข้าสู่ระบบ** → ตรวจว่าหน้าเว็บของ Kimi แสดง **รหัส**
   ตรงกับใน KODRA แล้วกด **อนุมัติ** (รหัสมีเวลาหมดอายุ ถ้าหมดให้เริ่มใหม่)
6. เมื่อขึ้น **เข้าสู่ระบบแล้ว · Kimi Code 2.x** ก็ใช้งานได้

KODRA ไม่เห็นรหัสผ่านของคุณ ข้อมูลการเข้าสู่ระบบเก็บในโฟลเดอร์ของ Kimi Code
(Desktop: `~/.kimi-code` บนเครื่องคุณ · เวอร์ชันเว็บ: โฟลเดอร์ส่วนตัวของคุณบนเซิร์ฟเวอร์ แยกจากผู้ใช้คนอื่น)

## เลือกโมเดลและส่งข้อความ

1. ในแชต เปิดตัวเลือกโมเดล → **Kimi Code** แล้วเลือกโมเดล หรือ **โมเดลเริ่มต้นของ Kimi**
   (โมเดลที่ตั้งไว้ในบัญชี Kimi)
2. ปรับระดับ **การคิด** ได้ในเมนูเดียวกัน (มีผลกับโมเดลที่เลือกถัดไป)
3. พิมพ์งานแล้วส่งเหมือนแชตปกติ ระหว่างทำงานจะเห็นการ์ด เช่น "กำลังแก้ไข …", "รัน … แล้ว"

**แชตของ Kimi Code แยกจากแชตอื่น** — การสลับระหว่าง Kimi Code กับโมเดลอื่นจะเริ่มแชตใหม่
แชตเดิมยังอยู่ครบ

## การอนุมัติคำสั่ง

- ตัวเลือก **ถามก่อนรันคำสั่งเทอร์มินัลทุกครั้ง** (ในหน้าตั้งค่า Kimi Code)
- ถ้าปิดไว้ คำสั่งอ่านอย่างเดียวแบบง่าย (`ls`, `cat`, `grep` …) จะรันได้เลย
- คำสั่งที่เสี่ยง เช่น ลบไฟล์, `git push`, `sudo` **ถามทุกครั้ง** แม้ปิดตัวเลือกนี้
- ในโหมด Ask และ Plan ระบบจะไม่ให้แก้ไฟล์หรือรันคำสั่งที่เปลี่ยนแปลงแอป

## ค่าใช้จ่าย

การใช้งานนับรวมใน **แพ็กเกจ Kimi Code ของคุณ** ไม่นับในวงเงินค่าใช้จ่ายของ KODRA
([ค่าใช้จ่าย AI](spend-and-routing.md))

## ข้อจำกัด

- ทีม AI ใช้กับแชต Kimi Code ไม่ได้ ([ทีม AI และสกิล](ai-teams-and-skills.md))
- ปุ่ม **ลองใหม่ (Retry)** คำตอบเดิมใช้กับแชต Kimi Code ไม่ได้ ให้ส่งข้อความใหม่แทน

## แก้ปัญหา

| ข้อความ | ทำอย่างไร |
|---|---|
| ยังไม่ได้ติดตั้ง Kimi Code CLI / เวอร์ชันเก่าเกินไป | ติดตั้งหรืออัปเดตด้วยคำสั่งด้านบน แล้วกด **รีเฟรชสถานะ** |
| Kimi Code is not signed in, or the sign-in expired | เข้าสู่ระบบใหม่ที่ **ตั้งค่า → AI → Kimi Code** |
| Kimi Code refused the request: 403 Your IP is not allowed to access this organization | ส่วนใหญ่เกิดจากรูปภาพ (เช่น screenshot) ที่ Kimi อัปโหลดไว้ในแชตก่อนหน้าหมดอายุ KODRA ล้างแคชรูปแล้ว **ลองส่งใหม่ให้อัตโนมัติ 1 ครั้ง** ถ้ายังขึ้นอีก ให้เริ่มแชตใหม่ ถ้าแชตใหม่ก็ยังขึ้น ให้ใช้ Kimi Code ใน KODRA Desktop |
| Kimi Code could not reach its model: … | ข้อความต่อท้ายคือเหตุผลจาก Kimi เช่น ใช้เกินโควตาของแพ็กเกจ รอสักพักแล้วลองใหม่ หรือตรวจสถานะแพ็กเกจในบัญชี Kimi |
| Kimi Code is still finishing an earlier task in this chat | รอให้งานก่อนหน้าจบ แล้วส่งใหม่ |

---

## English

Use your **Kimi Code** subscription through Moonshot's CLI instead of an API key, on Desktop and
the web version (experimental). Kimi plans; KODRA edits files and runs commands, so your usual
approvals still apply.

1. **Settings → AI → Kimi Code** → turn on **Use Kimi Code in the model picker**.
2. Desktop: install the CLI (2.8.1 or later) with one of the commands above and press refresh.
   Web: the server already has it; ask your admin if it says it is missing.
3. Pick the account region (Auto, kimi.com or kimi.ai), press **Sign in to Kimi Code**, open the
   login page, check that it shows the same code and approve.
4. In a chat, open the model picker → **Kimi Code** → choose a model (and a thinking level), then send.

Kimi Code chats are separate: switching between Kimi Code and another model starts a new chat.
Usage counts against your Kimi plan, not KODRA's spend caps. AI teams and Retry are not available
in Kimi Code chats. If you see *403 Your IP is not allowed to access this organization*, KODRA
clears Kimi's cached image uploads and retries once; if it persists, start a new chat, and if that
fails too, use Kimi Code in KODRA Desktop.
