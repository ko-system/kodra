---
title: เผยแพร่แอป Next.js
---

[← หน้าแรก](../index.md)

# เผยแพร่แอป Next.js (เวอร์ชันเว็บ)

ปุ่ม **Publish** ในแท็บ **เผยแพร่** ของเวอร์ชันเว็บรองรับแอป **Next.js** แล้ว ทั้ง App Router
และ Pages Router รวมถึง API route (`app/api/...` หรือ `pages/api/...`) ที่ทำงานฝั่งเซิร์ฟเวอร์
ได้ลิงก์สาธารณะ `https://<ชื่อ>.wt.in.th` เหมือนแอปอื่น

KODRA Desktop เผยแพร่ผ่าน [GitHub](../integrations/github.md) / Vercel ตามเดิม

## ไม่ต้องแก้ next.config

- KODRA ตรวจว่าเป็นแอป Next.js จาก `next` ใน `package.json` แล้ว build เป็น **เซิร์ฟเวอร์ Next.js**
  ให้เอง ไม่แก้ `next.config` หรือไฟล์ใดของคุณ
- ถ้าใน `next.config` ตั้ง `output: "export"` ไว้ จะเผยแพร่เป็นเว็บแบบไฟล์นิ่ง (static) แทน
  (API route ใช้ไม่ได้ในแบบนี้)
- ไม่รองรับ custom server (`server.js` ที่เขียนเอง)

## Environment variables ของเว็บจริง

แอปที่ต้องใช้ค่าลับ เช่น URL และรหัสของ Google Apps Script, key ของระบบชำระเงิน:

- KODRA ใช้ไฟล์ **`.env.production`** ถ้ามี (และไม่ได้ commit) ไม่งั้นใช้ **`.env.local`**
- โค้ดฝั่งเซิร์ฟเวอร์ (API route, Server Components, Server Actions) อ่านได้ทุกตัวแปร
- โค้ดที่รันในเบราว์เซอร์เห็น **เฉพาะตัวแปรที่ขึ้นต้นด้วย `NEXT_PUBLIC_`** — อย่าใส่ค่าลับในชื่อแบบนี้
- แท็บ **เผยแพร่** แสดง "Production environment" พร้อม **ชื่อ**ตัวแปรที่ใช้ (ไม่แสดงค่า)
- **แก้ไฟล์ env แล้ว KODRA จะ build และเผยแพร่ใหม่ให้เอง** ไม่ต้อง commit

แก้ค่าได้โดยบอก AI ในแชต เช่น *"ตั้งค่า GOOGLE_APPS_SCRIPT_URL ใน .env.local"*
หรือแก้ไฟล์ในแท็บโค้ด

### ค่าลับรั่วไปถึงเบราว์เซอร์ = ไม่เผยแพร่

ก่อนเผยแพร่ KODRA ตรวจไฟล์ที่ส่งถึงเบราว์เซอร์ว่ามีค่าของตัวแปรฝั่งเซิร์ฟเวอร์ติดไปหรือไม่ เช่น ใส่ค่าลับใน
`env: { ... }` ของ `next.config` หรือคัดลอกค่าลับไปไว้ในตัวแปร `NEXT_PUBLIC_…` ถ้าเจอ การเผยแพร่จะถูก
**บล็อก** และแสดงชื่อตัวแปรที่รั่ว (ไม่แสดงค่า) — ย้ายการใช้ค่านั้นไปไว้ในโค้ดฝั่งเซิร์ฟเวอร์ แล้วเผยแพร่ใหม่

## Build ไม่ผ่าน

- เวอร์ชันที่เผยแพร่อยู่ **ยังออนไลน์ตามเดิม** จนกว่า build ใหม่จะผ่าน
- KODRA ลอง build ใหม่ให้อัตโนมัติ **1 ครั้ง** หลัง 5 นาที ถ้ายังไม่ผ่านจะหยุดรอ
  จนกว่าคุณแก้โค้ด แก้ไฟล์ env หรือกด **Retry** ในแท็บ **เผยแพร่**
- ดูข้อความ error ท้าย build ในแท็บ **เผยแพร่** หรือกดให้ AI แก้ในแชต

## ตรวจว่าเว็บทำงาน

หลังเผยแพร่ KODRA เปิดหน้า `/` (หรือ `/api/health` ถ้ามี) เพื่อตรวจว่าเซิร์ฟเวอร์ตอบได้
ถ้าไม่ตอบจะย้อนกลับไปเวอร์ชันก่อนหน้าให้เอง ตั้งการตรวจเว็บจริงเพิ่มได้ใน
[สถานะเว็บไซต์จริง](production-monitoring.md)

---

## English

The web version's **Publish** button now publishes **Next.js** apps (App Router or Pages Router,
including API routes) to a public `https://<name>.wt.in.th` link. KODRA detects `next` in
`package.json` and builds a Next.js server without touching your `next.config`; `output: "export"`
publishes a static site instead, and custom servers are not supported.

Production variables come from an uncommitted `.env.production`, or else `.env.local`. Server code
sees all of them; the browser only sees `NEXT_PUBLIC_` ones. Editing the env file republishes the
app without a commit. If a server-side secret shows up in files sent to the browser (for example
through `next.config` `env` or a `NEXT_PUBLIC_` copy), publishing is blocked and only the variable
name is shown. A failed build keeps the live version online, retries once after 5 minutes, then
waits for a change or **Retry**. Desktop users publish through GitHub or Vercel.
