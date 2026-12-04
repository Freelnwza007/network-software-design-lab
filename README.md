# แบบฝึกหัด บทที่ 4: การออกแบบซอฟต์แวร์เครือข่าย (Network Software Design)

## ผู้จัดทำ
- ชื่อ-นามสกุล: `[ใส่ชื่อ-นามสกุล]`
- รหัสนักศึกษา: `[ใส่รหัสนักศึกษา]`

## โครงสร้างโปรเจกต์
```text
my-assignment-repo/
├── README.md
├── .gitignore
├── load-balance/     # แบบฝึกหัดที่ 1: Load Balancer (HAProxy + Flask)
├── monitor/          # แบบฝึกหัดที่ 2: Server Monitoring System
└── docs/screenshots/ # ภาพผลการทำงาน
```

> ทั้งสองแบบฝึกหัดใช้พอร์ต `8080` ให้รันทีละอัน และสั่ง `docker-compose down` ก่อนสลับ

---

## แบบฝึกหัดที่ 1: Load Balancer

HAProxy กระจายคำขอแบบ Round Robin ไปยัง Backend Servers 2 ตัว

```bash
cd load-balance
docker-compose up --build
```
เปิด `http://localhost:8080` แล้วรีเฟรช ข้อความจะสลับระหว่าง Server 1 และ Server 2

**Server 1**

![Server 1](docs/screenshots/ex1-server1.png)

**Server 2**

![Server 2](docs/screenshots/ex1-server2.png)

---

## แบบฝึกหัดที่ 2: ระบบตรวจสอบสถานะเซิร์ฟเวอร์

Backend ตรวจสอบสถานะเซิร์ฟเวอร์ตาม `monitor/config/servers.json` และ Frontend แสดง Online / Offline

```bash
cd monitor
docker-compose up --build
```
เปิด `http://localhost:8080`

ทดสอบจำลองล่ม: แก้ `config/servers.json` ให้เชื่อมต่อไม่ได้ แล้วสั่ง `docker-compose restart backend`

**สถานะปกติ (Online)**

![Online](docs/screenshots/ex2-online.png)

**จำลองเซิร์ฟเวอร์ล่ม (Offline)**

![Offline](docs/screenshots/ex2-offline.png)
