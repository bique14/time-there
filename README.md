# World Clock

Static site (HTML ไฟล์เดียว) ไม่ต้อง build ไม่ต้องใช้ API — ใช้ Intl API ของเบราว์เซอร์ จึงรองรับ DST อัตโนมัติ

## ใช้งาน
เปิด `index.html` ได้เลย หรืออัปโหลดขึ้น host ใดก็ได้ (Netlify Drop, GitHub Pages, Cloudflare Pages, Vercel ฯลฯ)

## ฟีเจอร์
- เลือกเมืองต้นทาง + ปรับวัน/เวลาต้นทางอิสระ, ปุ่ม ±1 ชม. / ±1 วัน, ปุ่ม “ตอนนี้” กลับไปเวลาจริง
- แสดงวันที่เต็ม, ป้าย “พรุ่งนี้/เมื่อวาน”, ส่วนต่าง +/− ชม. จากต้นทาง และ UTC offset
- เพิ่ม/ลบเมือง (ค้นหาไทย/อังกฤษ, มีเมืองหลัก ~55 เมือง + IANA timezone ทั้งหมด)
- แถบเช้า-กลางคืนในแต่ละเมือง, โหมด 12/24 ชม., คัดลอกสรุปเป็นข้อความ
- จำค่าไว้ใน localStorage, รองรับ dark mode

## PWA / ออฟไลน์
- ไฟล์: `manifest.webmanifest`, `sw.js`, `icon-*.png`, `apple-touch-icon.png`
- Service worker ทำงานเฉพาะบน **https** (หรือ localhost) — เปิดแบบ `file://` ยังใช้งานได้แต่ติดตั้ง/ออฟไลน์ไม่ได้
- ติดตั้ง: Android/Chrome กด “ติดตั้งแอป”, iPhone: Safari → Share → Add to Home Screen
- แก้ไฟล์แล้ว deploy ใหม่ ให้เปลี่ยนค่า `V` ใน `sw.js` (เช่น `wc-v3`)
