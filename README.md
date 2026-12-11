# AMS Portal (GitHub Pages)

ศูนย์รวมระบบงานและข่าวประกาศ แผนก AMS · GUSCO
ข้อมูลดึงสดจาก Google Sheet `14BYbs_25He1q3dQYmhgDsFOB_OF0EyID_Wccg2GZLBg`

| ชีต | คอลัมน์ | ใช้ทำอะไร |
|---|---|---|
| `Sheet1` | Detail, Link, ลักษณะของ App | การ์ดระบบงาน |
| `News` | title, detail, type, date, id | ข่าวประกาศ (เรียงวันที่ใหม่ → เก่า) |

แก้ข้อมูลในชีตแล้วเว็บจะอัปเดตเองเมื่อรีเฟรช ไม่ต้องแก้โค้ด

## ไฟล์

- `index.html` — หน้าเว็บทั้งหมด (HTML + CSS + JS ในไฟล์เดียว)
- `ams-logo.png` — โลโก้ AMS ที่มุมซ้ายบน
- `manifest.webmanifest`, `icon-*.png`, `favicon-32.png` — ไอคอนสำหรับเพิ่มลงหน้าจอโฮมมือถือ
- `.nojekyll` — ให้ GitHub Pages เสิร์ฟไฟล์ตรง ๆ

## ขั้นตอนขึ้น GitHub Pages

1. ที่ชีต กด **แชร์** → การเข้าถึงทั่วไป = **ทุกคนที่มีลิงก์** · สิทธิ์ = **ผู้มีสิทธิ์อ่าน**
2. GitHub → **New repository** เช่น `ams-portal` (Public)
3. **Add file → Upload files** → ลากไฟล์ทั้งหมดในโฟลเดอร์นี้ขึ้นไป → **Commit changes**
4. **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main` / `(root)` → **Save**
5. รอ 1–2 นาที เว็บจะอยู่ที่ `https://<ชื่อบัญชี>.github.io/ams-portal/`

## หมายเหตุ

- ถ้าชีตไม่ได้แชร์แบบอ่านได้ เว็บจะใช้ "ข้อมูลสำรอง" ที่ฝังไว้ในโค้ด (มุมขวาล่างจะขึ้นจุดสีส้ม)
- เปลี่ยนชีตต้นทาง: แก้ `SHEET_ID` ใน `index.html`
- สีขอบการ์ดข่าวตามคอลัมน์ `type`: glacier, info, urgent, warning, success, event
