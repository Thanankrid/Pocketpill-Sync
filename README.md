# 💊 Pocketpill-Sync (ระบบกล่องยาอัจฉริยะ)

![Node.js](https://img.shields.io/badge/Backend-Node.js%20%2F%20Express%205-339933?style=flat-square&logo=nodedotjs)
![Database](https://img.shields.io/badge/Database-SQLite%20(better--sqlite3)-003B57?style=flat-square&logo=sqlite)
![Hardware](https://img.shields.io/badge/IoT-ESP32-E7352C?style=flat-square&logo=espressif)
![LINE](https://img.shields.io/badge/Notify-LINE%20Messaging%20API-00C300?style=flat-square&logo=line)

**Pocketpill-Sync** คือระบบหลังบ้าน (Backend API) และหน้าเว็บจัดการสำหรับกล่องยาอัจฉริยะ (ทำงานร่วมกับบอร์ด ESP32) ช่วยให้ลูกหลานหรือผู้ดูแลสามารถตั้งเวลาทานยา ดูประวัติการทานยาย้อนหลัง และรับการแจ้งเตือนผ่าน **LINE** ได้แบบเรียลไทม์ ทั้งตอนที่ผู้สูงอายุทานยาเสร็จแล้ว หรือตอนที่ลืมทานยาเกินเวลาที่กำหนด

---

## ✨ ฟีเจอร์หลักของระบบ

- **ตั้งเวลาทานยา 4 ช่วงเวลา:** รองรับการตั้งเวลา **เช้า (`morning`), เที่ยง (`noon`), เย็น (`evening`), และก่อนนอน (`bedtime`)** ผ่านหน้าเว็บไซต์ แล้วซิงก์ข้อมูลลงกล่องยา ESP32 อัตโนมัติ
- **แจ้งเตือนผ่าน LINE เมื่อทานยา:**
  - **ทานตรงเวลา:** ส่งข้อความแจ้งผู้ดูแลทันที พร้อมบอกเวลานัดรอบถัดไป
  - **ทานล่าช้า:** คำนวณเวลาที่ช้าไป (วินาที/นาที) และแจ้งเวลาของรอบถัดไปที่ระบบเลื่อนให้
- **ระบบตามเตือนอัตโนมัติ (Cron Job):** เช็กทุกๆ 5 นาที หากเลยเวลานัดเกิน **30 นาที** แล้วยังไม่มีการเปิดกล่องยา ระบบจะยิงแจ้งเตือนเข้า LINE ทันที (มีระบบกันส่งแจ้งเตือนซ้ำในวันเดียวกัน)
- **เชื่อมบัญชี LINE อัตโนมัติผ่าน Webhook:** แค่แอดเพื่อนหรือทักแชตหา LINE Official Account ระบบจะผูก `line_user_id` เข้ากับกล่องยาให้เอง
- **หน้าเว็บ UI ใช้งานง่าย:** มีหน้าตั้งเวลา (`index.html`) และหน้าดูประวัติการทานยา (`history.html`) แยกสถานะตรงเวลา/ล่าช้าชัดเจน

---

## 🏗️ สถาปัตยกรรมระบบ (System Architecture)

```mermaid
flowchart LR
    Web["หน้าเว็บจัดการ\n(ตั้งเวลา / ดูประวัติ)"] <-->|REST API| Server
    ESP32["กล่องยา ESP32"] <-->|Sync เวลา / ส่ง Log| Server
    subgraph Server ["Node.js Server (Express + Cron)"]
        API["Express Routes"]
        Cron["Cron Job (เช็กทุก 5 นาที)"]
        DB[("SQLite\nsmart-medicine-box.db")]
        API <--> DB
        Cron <--> DB
    end
    Server -->|Push Message| LINE["LINE Messaging API"]
    LINE -->|Webhook Event| Server
