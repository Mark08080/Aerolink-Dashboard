<div align="center">
  <img src="favicon.svg" width="84" alt="PKRU Air Quality Monitor logo">
  <h1>PKRU Air Quality Monitor</h1>
  <p><strong>ระบบเฝ้าระวังคุณภาพอากาศ มหาวิทยาลัยราชภัฏภูเก็ต</strong></p>
  <p>ติดตาม PM2.5 อุณหภูมิ และความชื้นจาก 3 จุดตรวจวัดบนแผนที่เดียว</p>
  <p>
    <a href="https://mark08080.github.io/Aerolink-Dashboard/"><strong>เปิดเว็บไซต์สด ↗</strong></a>
    &nbsp;·&nbsp;
    <a href="https://mark08080.github.io/Aerolink-Dashboard/dashboard.html">เปิดแดชบอร์ด</a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-181717?style=flat-square&logo=github" alt="Hosted on GitHub Pages">
    <img src="https://img.shields.io/badge/Vanilla-JavaScript-f7df1e?style=flat-square&logo=javascript&logoColor=black" alt="Vanilla JavaScript">
    <img src="https://img.shields.io/badge/Responsive-Mobile%20%26%20Desktop-2f855a?style=flat-square" alt="Responsive">
  </p>
</div>

---

## เกี่ยวกับโครงการ

เว็บไซต์แสดงข้อมูลคุณภาพอากาศของมหาวิทยาลัยราชภัฏภูเก็ต เพื่อให้ผู้ใช้ตรวจดูค่าฝุ่นและสภาพอากาศจากจุดตรวจวัดทั้ง 3 แห่ง พร้อมดูแผนที่ ข้อมูลย้อนหลัง และการพยากรณ์

## จุดเด่น

- แสดงค่า PM2.5 อุณหภูมิ และความชื้นจากจุดตรวจวัด 3 แห่ง
- แผนที่ตำแหน่งเซนเซอร์และแดชบอร์ดรายละเอียด
- ข้อมูลล่าสุดและกราฟย้อนหลังจาก Aerolink API
- พยากรณ์คุณภาพอากาศและสภาพอากาศ
- รองรับภาษาไทย/อังกฤษและหน้าจอมือถือ
- หน้าเว็บเผยแพร่ผ่าน GitHub Pages

## เส้นทางข้อมูล

~~~mermaid
flowchart LR
    S[ESP32 หรือ Simulator] --> M[Mosquitto MQTT]
    M --> I[ingest.py]
    I --> DB[InfluxDB]
    DB --> API[FastAPI]
    API --> T[Cloudflare Tunnel]
    T --> WEB[GitHub Pages]
~~~

## เปิดเว็บไซต์ในเครื่อง

ใช้ Windows แล้วดับเบิลคลิก **start-dashboard-v2.bat** เพื่อเปิดแดชบอร์ด หรือสั่งเปิดหน้าแรกจาก CMD:

~~~cmd
start-dashboard-v2.bat index
~~~

สคริปต์เลือกพอร์ตให้เอง โดยพยายามใช้ **http://localhost:3000** ก่อน เพื่อให้ตรงกับรายการ CORS ที่ API อนุญาต

## การตั้งค่า API

ไฟล์ **config.js** ใช้กำหนด URL หลักของ Aerolink API:

~~~js
window.PKRU_API_CONFIG = {
  baseUrl: 'https://your-api-tunnel.trycloudflare.com'
};
~~~

เปลี่ยน baseUrl ให้เป็น URL ปัจจุบันของ API โดยไม่ต่อท้าย /api เมื่อ Cloudflare Quick Tunnel เปลี่ยน URL ต้องอัปเดตค่านี้และส่ง commit ใหม่ขึ้น GitHub

ห้ามใส่ API token หรือรหัสผ่านในไฟล์ JavaScript ฝั่งเว็บ ให้เก็บข้อมูลลับไว้ฝั่ง API เท่านั้น

## ไฟล์สำคัญ

| ไฟล์ | หน้าที่ |
| --- | --- |
| index.html | หน้าแรกของเว็บไซต์ |
| dashboard.html | แผนที่และแดชบอร์ดเซนเซอร์ |
| config.js | URL API และการจับคู่จุดตรวจวัด |
| api.js | เชื่อม API และแปลงข้อมูลให้เว็บ |
| app.js | การทำงานหลักของแดชบอร์ด |
| site.js | พฤติกรรมของหน้าแรก |
| site.css, index.css, dashboard-redesign.css | รูปแบบหน้าเว็บ |

## API ที่เว็บไซต์ใช้

- /api/health — ตรวจสถานะ API
- /api/buildings — รายชื่อจุดตรวจวัดและพิกัด
- /api/latest — ค่าล่าสุดจากเซนเซอร์
- /api/history?hours=24 — ข้อมูลย้อนหลัง

เว็บต้องเข้าถึง API ผ่าน HTTPS และ API ต้องอนุญาต origin https://mark08080.github.io สำหรับ CORS จึงจะอ่านข้อมูลจากเบราว์เซอร์ได้

## เทคโนโลยี

HTML · CSS · JavaScript · GitHub Pages · FastAPI · InfluxDB · MQTT · OpenStreetMap

## ข้อควรทราบ

ค่าที่แสดงขึ้นอยู่กับการทำงานของเซนเซอร์และ API ใช้เพื่อเฝ้าระวังเบื้องต้น ไม่ใช่ข้อมูลอ้างอิงทางการแพทย์หรือกฎหมาย หากใช้ข้อมูลจาก simulator ค่าที่เห็นเป็นข้อมูลทดสอบ
