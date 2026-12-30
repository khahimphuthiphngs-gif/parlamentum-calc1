# Parlamentum Company Calculator — ชุดพร้อมขึ้น GitHub + Netlify

## ไฟล์ในชุดนี้
- `index.html` — หน้าเว็บคำนวณบริษัท (โหลด `market.json` อัตโนมัติทุกครั้งที่เปิดหน้า + ปุ่มรีเฟรช + ส่งออก/นำเข้า JSON)
- `market.json` — ข้อมูลกลางราคาตลาดโลก 22 รายการ และค่าเงิน 6 ทวีป
- `scripts/update_market.mjs` — สคริปต์อัปเดต `market.json`
- `.github/workflows/update-market.yml` — ตั้งเวลา GitHub Actions ทุก 30 นาที

## ขั้นตอนใช้งาน (4 ขั้น)
1. สร้าง Repository ใหม่บน GitHub (ตั้งชื่อเช่น `parlamentum-calc`)
2. แตกไฟล์ zip นี้แล้วอัปโหลดไฟล์ทั้งหมดขึ้น repo
3. ใน Netlify ไปที่ Project ของคุณ (`frabjous-choux-122a2e`) → **Project configuration → Build & deploy → Link repository** แล้วเลือก repo ที่เพิ่งสร้าง (ช่อง Build command และ Publish directory ปล่อยว่างได้)
4. วิธีอัปเดตราคากลางให้ทุกคนเห็นพร้อมกัน:
   - **แบบง่ายสุด:** แก้ราคาบนหน้าเว็บ → กด **ส่งออก market.json** → นำไฟล์ไปแทนที่ `market.json` บน GitHub (Netlify จะอัปเดตเว็บเองใน ~10 วินาที)
   - **แบบอัตโนมัติทุก 30 นาที:** หากมี API/JSON สาธารณะที่เปิดให้ดึงได้ ให้ไปที่ GitHub → **Settings → Secrets and variables → Actions** → เพิ่ม `MARKET_SOURCE_URL`
