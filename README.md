# ห้องสมุดดนตรีสมเด็จพระเทพรัตน์ฯ (Sirindhorn Music Library v2)

เว็บแอปพลิเคชันต้นแบบสำหรับ **ห้องสมุดดนตรีสมเด็จพระเทพรัตน์ฯ** พัฒนาต่อยอดจาก `My-Web1` โดยแบ่งไฟล์หน้าเว็บและโมดูลแยกตามหัวข้ออย่างเป็นระบบ เพื่อง่ายต่อการนำไปแก้ไขและเชื่อมโยงกับฐานข้อมูลจริง (SQL / REST API / Alma)

---

## โครงสร้างไฟล์แยกตามหัวข้อ (Topic-Separated Structure)

```text
Sirindhorn-Music-Library-v2/
├── index.html                  # หน้าแรก (Hero Banner, Search, 10 ประเภททรัพยากร 2x5, คอลเลกชัน, ข่าว, FAQ)
├── about.html                  # เกี่ยวกับเรา & ตารางเวลาเปิด-ปิดห้องสมุด / วันหยุดพิเศษ
├── resources.html              # คลังทรัพยากรดนตรี 10 ประเภท พร้อมตัวกรองหมวดหมู่
├── advanced-search.html        # สืบค้นปกติ & ตัวเลือกกรองค้นหาขั้นสูง (พับซ่อนจนกว่าผู้ใช้จะเปิดใช้งาน)
├── collections.html            # คอลเลกชันพิเศษ 9 ชุด (Accordion) & คลังความรู้อื่นๆ
├── news.html                   # ข่าวสาร โครงการ นิทรรศการ และโครงร่างประชุมวิชาการ
├── floor-map.html              # แผนที่ตำแหน่งชั้นหนังสือแบบ Interactive (โซน A–F)
├── shelf.html                  # ชั้นวางส่วนตัว (Personal Shelf — สำหรับสมาชิกที่เข้าสู่ระบบ)
├── contact.html                # ติดต่อเรา, ถามบรรณารักษ์ (Guest Lock / Member Pre-fill) และ FAQ
├── admin.html                  # ระบบหลังบ้าน (สิทธิ์ผู้ใช้/สมาชิก, Audit Log, เวลาทำการ, จัดเรียงหน้าแรก)
├── README.md                   # เอกสารโครงสร้างและการใช้งาน
├── start-server.ps1            # สคริปต์เปิด Local Web Server บน Windows (PowerShell)
├── sql/
│   └── schema.sql              # โครงสร้างตาราง SQL (รวมตาราง members & personal_shelf)
└── assets/
    ├── css/
    │   ├── styles.css          # ธีมหลัก (#BA55D3), Full-width Layout (1440px), Accessibility Modes
    │   └── admin.css           # สไตล์เฉพาะส่วนระบบหลังบ้าน (Admin Portal)
    ├── images/                 # ภาพถ่ายประกอบห้องสมุด แผ่นเสียง โน้ตเพลง เครื่องดนตรีไทย
    └── js/
        ├── i18n.js             # ระบบ 2 ภาษา (TH / EN)
        ├── data-seed.js        # ข้อมูลตั้งต้น (ทรัพยากร, คอลเลกชัน, สมาชิกทดสอบ, ผู้ดูแล, เวลาทำการ)
        ├── db-adapter.js       # Data Access Layer (LocalStorage / REST API / Alma Count Sync)
        ├── audio-qr.js         # เพลงประกอบ Web Audio API & ตัวสร้าง QR Code SVG
        ├── layout.js           # Top Bar, Accessibility Dropdown, Navbar, Auth Modal & Guest Popup
        ├── admin.js            # Controller ระบบหลังบ้านทั้ง 10 โมดูล
        └── pages/              # Script แยกตามหน้าหัวข้อ
            ├── home.js
            ├── about.js
            ├── resources.js
            ├── advanced-search.js
            ├── collections.js
            ├── news.js
            ├── floor-map.js
            ├── shelf.js
            └── contact.js
```

---

## บัญชีทดสอบ (Demo Accounts)

### สมาชิกเว็บไซต์ (Member Mode)
- `nattaporn` / `1234` (**ณัฐพร วงศ์ดนตรี**)
- `member` / `member123` (**ชนินทร์ ก้องกังวาน**)
- หรือกด **สมัครสมาชิกใหม่** ผ่านหน้าต่างเข้าสู่ระบบได้ทันที

### เจ้าหน้าที่และผู้ดูแลระบบ (`admin.html`)
- **Super Admin**: `admin` / `admin123`
- **Librarian**: `librarian` / `lib123`
- **Content Editor**: `editor` / `edit123`

---

## วิธีเปิดใช้งาน (Local Preview)

1. คลิกขวา `start-server.ps1` -> **Run with PowerShell** (เปิดที่ `http://localhost:8080/`) หรือเปิด `index.html` โดยตรงผ่านเบราว์เซอร์
2. หากต้องการเชื่อม Database จริง (MySQL / PostgreSQL + Alma) สามารถนำ `sql/schema.sql` ไปสร้างตาราง แล้วปรับโหมดเป็น `rest` ใน `admin.html` > **System Settings & DB**
