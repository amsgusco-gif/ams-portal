# AMS Portal บน GitHub Pages

แสดงหน้า AMS Portal (Google Apps Script) เต็มจอภายใต้ลิงก์ GitHub
แถบที่อยู่เว็บยังเป็นลิงก์ GitHub ไม่เด้งไป script.google.com

- ลิงก์สำหรับแจกผู้ใช้: **https://amsgusco-gif.github.io/AMS-Asset-Management-RR/**
- Web App ต้นทาง: `https://script.google.com/macros/s/AKfycbzwco1XWutRDBVOy0NkheAQZHNmVFhvSJkTka-PwRRrg8BV3goD19__AU1LPaebKb1f/exec`

## ⚠️ ต้องตั้งค่าใน Apps Script 1 จุด

Apps Script ไม่ยอมให้เว็บอื่นแสดงหน้าของมันไว้ข้างใน จนกว่าจะอนุญาตใน `doGet` ของ Code.gs
ให้เพิ่ม `.setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)` ต่อท้ายคำสั่งที่ส่งหน้า Index กลับไป
แล้ว Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy

ถ้ายังไม่ได้ตั้ง หน้า GitHub จะขึ้นว่า "script.google.com ปฏิเสธการเชื่อมต่อ"

## ไฟล์

- `index.html` — หน้า GitHub ที่แสดง AMS Portal เต็มจอ
- `manifest.webmanifest`, `icon-*.png`, `favicon-32.png`, `ams-logo.png` — ไอคอน AMS (เพิ่มลงหน้าจอโฮมได้)
- `.nojekyll` — ให้ GitHub Pages เสิร์ฟไฟล์ตรง ๆ

## ลิงก์ภายใน Portal

ลิงก์ไปยังระบบอื่นใน Portal ควรเปิดเป็นแท็บใหม่ (`target="_blank"`) หรือ `target="_top"`
เพราะหน้า Portal อยู่ในกรอบของ GitHub

## ถ้ากด New deployment แล้วได้ลิงก์ใหม่

แก้ `EXEC_URL` ใน `index.html` บรรทัดเดียว
