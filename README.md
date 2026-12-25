# บัญชีการเงินครอบครัว ชัช-แหม่ม (Android PWA)

Progressive Web App (PWA) สำหรับบันทึกและสรุปบัญชีการเงินครอบครัว 2 ผู้ใช้ เชื่อมต่ออ่าน/เขียนข้อมูลกับ Google Sheets ผ่าน Google Apps Script JSON API (`doPost`)

## การใช้งานบน Android
1. เปิดหน้า GitHub Pages ของ Repository นี้ด้วย Google Chrome บน Android
2. วางลิงก์ Apps Script Web App (`https://script.google.com/macros/s/.../exec`) และใส่ PIN 4 หลัก
3. กดปุ่ม **📲 ติดตั้ง** (หรือเมนู Chrome → เพิ่มลงหน้าจอหลัก / ติดตั้งแอป) เพื่อใช้งานเต็มจอแบบแอปมือถือ
4. ใช้ปุ่ม **📤 คัดลอกลิงก์ส่งให้คุณแหม่ม** ในแท็บตั้งค่า เพื่อให้เครื่องที่ 2 เชื่อมต่อชีตเดียวกันทันที

> หมายเหตุ: ไม่มีการเก็บ PIN, API Key, ลิงก์ Google Sheet หรือข้อมูลการเงินใดๆ ไว้ใน Repository นี้ ข้อมูลทั้งหมดเก็บอยู่ใน Google Sheet ส่วนตัวและ `localStorage` บนเครื่องผู้ใช้เท่านั้น
