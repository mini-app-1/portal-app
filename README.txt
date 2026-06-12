== วิธีติดตั้ง App Portal เป็น PWA ==

ไฟล์ในชุดนี้:
  index.html   - ตัวแอพทั้งหมด (HTML/CSS/JS ในไฟล์เดียว)
  manifest.json - ข้อมูล PWA (ชื่อ, icon, สี)
  sw.js        - service worker (ทำให้เปิด offline ได้ + ติดตั้งได้)
  icon-192.png, icon-512.png - icon ของแอพ

ขั้นตอน (PWA ต้องรันบน HTTPS เท่านั้น):

วิธีที่ง่ายสุด - GitHub Pages (ฟรี):
  1. สร้าง repo ใหม่บน github.com
  2. อัปโหลดไฟล์ทั้ง 5 ไฟล์นี้ขึ้น repo
  3. ไปที่ Settings > Pages > เลือก branch main > Save
  4. เปิด URL ที่ได้ (เช่น https://username.github.io/repo/) บนมือถือหรือ desktop
  5. มือถือ: เมนูเบราว์เซอร์ > "Add to Home Screen" / "ติดตั้งแอป"
     Desktop Chrome/Edge: ไอคอนติดตั้ง (จอ+ลูกศร) ที่ address bar

ทางเลือกอื่น: Netlify Drop (drop.netlify.com - ลากโฟลเดอร์วางได้เลย), Cloudflare Pages, Vercel

ทดสอบบนเครื่องตัวเอง:
  python3 -m http.server 8000
  แล้วเปิด http://localhost:8000 (localhost ถือเป็น secure ติดตั้ง PWA ได้)

หมายเหตุ:
- ข้อมูลรายการแอพเก็บใน localStorage ของเบราว์เซอร์ (อยู่ในเครื่อง ไม่ sync ข้ามเครื่อง)
- icon ของแต่ละเว็บดึงจาก Google favicon service อัตโนมัติ
