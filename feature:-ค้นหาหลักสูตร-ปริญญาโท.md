# Flow ค้นหาหลักสูตร ปริญญาโท
Flow/Feature ที่เลือกมาคือ Flow ค้นหาหลักสูตร ปริญญาโท
* [**User Flow**](#User-Flow)
* [**UI Flow**](#UI-Flow)
* [**Acceptance Test**](#Acceptance-Test)
* [**การทดสอบในแต่ละ level**](#การทดสอบในแต่ละ-level)
* [**Technical**](#Technical)

Project Management Tool ที่ใช้สำหรับการวางแผนและการแตก Tasks
> https://app.asana.com/0/1202251887975175/list
## User Flow
1. เมื่อผู้ใช้เข้าสู่ flow นี้ จะพบกับหน้า `Master Explore Page` หรือก็คือหน้าสำหรับค้นหาหลักสูตร-ปริญญาโท

## UI Flow
<div align='center'><img src='https://github.com/kulasatee/sw-dev-final-exam/blob/main/wiki/ui.png' width='100%'></img></div><br>

### Master Explore Page
* เมื่อผู้ใช้ เข้ามายังหน้า `Master Explore Page` ทางด้านบนจะพบกับช่องค้นหาต่าง  ๆ เพื่อ filter ค้นหาหลักสูตรที่เปิด ประกอบไปด้วย `ค้นหา` `คณะ` `รอบรับสมัคร` `โครงการ` `หลักสูตรไทย/นานาชาติ` และ `คำค้นหาเพิ่มเติม`
* เมื่อผู้ใช้ filter เพื่อค้นหาหลักสูตรที่ต้องการ ข้อมูลจะแสดงขึ้นมาเป็น card ข้อมูลของหลักสูตรนั้น ๆ พร้อมบอกจำนวนหลักสูตรที่ค้นหาพบ
* แต่ละ card ประกอบไปด้วยปุ่ม สมัคร ประกาศรับสมัคร คุณสมบัติผู้สมัคร เพื่อให้ผู้ใช้ได้กดเพื่อเข้าสู่ flow อื่น ๆ

## Acceptance Test
* เขียนผลลัพธ์ที่คาดหวังที่ flow นี้สามารถทำได้
> [**https://docs.google.com/spreadsheets/d/11BMGtMzCJYfsCYvvAbryRK5Rq5vRGko3jZaYHYUtbSk/edit?usp=sharing**](https://docs.google.com/spreadsheets/d/11BMGtMzCJYfsCYvvAbryRK5Rq5vRGko3jZaYHYUtbSk/edit?usp=sharing)

## การทดสอบในแต่ละ level
### Unit Testing
* ทดสอบแต่ละส่วนใน project structure เช่น ทดสอบ router
* ทดสอบการแสดงผลต่าง ๆ ว่าแสดงผลถูกต้องตามที่ออกแบบไว้หรือไม่
* ใช้ `Jest` ในการทดสอบ  

### Component Testing
* ทดสอบการทำงานร่วมกัน โดยจำลอง External Service และ DB ขึ้นมา เมื่อทดสอบเสร็จก็ลบทิ้งอัตโนมัติ
* ใช้ `Cypress` ในการทดสอบ

### End-to-End Testing
* ทดสอบ flow ทั้งหมดของการทำงาน ตาม `Acceptance Test`

## Technical
### Frontend
* UI Design
* Coding - Vue.js
* Styling - Bulma
* Testing - Unit Tesing & Component Testing
* Deployment - Docker

### Backend
* Express
* Deployment - Docker

### Database
* MySQL
> จัดทำ Cloud Database บน AWS โดยใช้ service RDS เพื่อให้รองรับ Database แบบ SQL ในรูปแบบ cloud โดยมี table เพื่อเก็บข้อมูล ดังนี้
* announcement (ประกาศรับสมัคร)
* faculty (คณะ)
* application-round (รอบรับสมัคร)
* program (โครงการ)
* syllabus (หลักสูตร)
***
[**Back to top**](#Flow-ค้นหาหลักสูตร-ปริญญาโท)
