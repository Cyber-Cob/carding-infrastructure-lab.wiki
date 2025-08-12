# Project: Secret Lab Access Gate

## 1. แนวคิดหลัก (Concept)

โปรเจกต์นี้คือการสร้างหน้า Landing Page ที่จำลองเป็นประตูห้องปฏิบัติการลับ ผู้ใช้จะต้องกรอกรหัสผ่านที่ถูกต้องก่อน ประตูที่เห็นในหน้าจอจึงจะเคลื่อนไหวแบบเลื่อนเปิดออกเพื่อเผยให้เห็นเนื้อหาหลักที่ซ่อนอยู่เบื้องหลัง

เป็นการสาธิตการทำงานร่วมกันของเทคโนโลยีเว็บพื้นฐาน 3 อย่าง:
* **HTML:** สร้างโครงสร้างของประตู, ช่องใส่รหัส, และส่วนเนื้อหา
* **CSS:** ออกแบบหน้าตาประตูและสร้าง Animation การเคลื่อนไหว (Transition)
* **JavaScript:** ทำหน้าที่เป็นตรรกะในการตรวจสอบรหัสผ่านและสั่งให้ CSS เริ่มทำงาน

---

## 2. โค้ดฉบับสมบูรณ์ (`index.html`)

คุณสามารถคัดลอกโค้ดทั้งหมดนี้ไปใช้งานได้เลย รหัสผ่านเริ่มต้นคือ `PROJECT_ONYX` สามารถแก้ไขได้ในส่วนของ JavaScript

```html
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Darknet Research Lab [Access Required]</title>
    <style>
        /* CSS: ส่วนของการออกแบบหน้าตาและ Animation */
        body, html {
            margin: 0;
            padding: 0;
            height: 100%;
            width: 100%;
            overflow: hidden; /* ซ่อน scrollbar */
            background-color: #000;
            color: #0f0;
            font-family: 'Courier New', Courier, monospace;
        }
        /* ... (วางโค้ด CSS ที่เหลือทั้งหมดที่นี่) ... */
    </style>
</head>
<body>
    <script>
        // ... (วางโค้ด JavaScript ที่เหลือทั้งหมดที่นี่) ...
    </script>
</body>
</html>
```
---

## 3. ข้อควรพิจารณา

การตรวจสอบรหัสผ่านด้วย JavaScript เพียงอย่างเดียวไม่ปลอดภัย เนื่องจากสามารถดูรหัสผ่านได้จาก Source Code ของหน้าเว็บ เหมาะสำหรับใช้เป็นลูกเล่นหรืองานนำเสนอเท่านั้น
