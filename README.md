# English Speaking Coach PWA

## เปิดใช้งาน
- เปิด `index.html` เพื่อทดลองใช้งานในเบราว์เซอร์ (บางความสามารถ เช่นไมโครโฟน ต้องใช้ HTTPS)
- สำหรับติดตั้งบน iPhone: เผยแพร่ไฟล์ทั้งหมดไว้บน HTTPS เช่น GitHub Pages แล้วเปิด URL ด้วย Safari > Share > Add to Home Screen

## ข้อจำกัดสำคัญ
- เก็บประวัติในเครื่องด้วย localStorage และมี Service Worker สำหรับ cache ไฟล์หลัก
- เสียงอ่านประโยคใช้ Speech Synthesis ของอุปกรณ์
- การถอดเสียงใช้ Web Speech Recognition เมื่อเบราว์เซอร์รองรับ; Safari/iOS อาจแตกต่างตามรุ่นและภาษา
- มี grammar checks เบื้องต้นแบบออฟไลน์
- การตรวจภาษาเชิงลึกด้วย AI ยังต้องมี backend ที่ปลอดภัย ผู้ใช้สามารถกำหนด URL ใน Settings ได้ โดย backend ควรรับ POST JSON และตอบ JSON เช่น {"corrected":"...","explanation":"...","score":85}
- ห้ามฝัง API key ไว้ใน HTML/JavaScript ฝั่งผู้ใช้
