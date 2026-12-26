# อนพัช จันทร์จำนงค์

**Anapat Junjumnong (Ohm)** · Business Computer, Mahasarakham University

นักศึกษาสาขาคอมพิวเตอร์ธุรกิจ มหาวิทยาลัยมหาสารคาม\
พัฒนาระบบไอที เว็บแอปพลิเคชัน และแดชบอร์ดข้อมูล

<img src="images/icon-email.svg" width="20" height="20" align="center" alt="อีเมล"> [anapat.jjn@gmail.com](mailto:anapat.jjn@gmail.com) · [English version](README.en.md)

| โปรเจกต์ | ประเภท | เทคโนโลยีหลัก |
|---|---|---|
| [MBS Smart Repair](#mbs-smart-repair) | ระบบแจ้งซ่อมผ่าน LINE | Node.js, MariaDB, LINE API |
| [MBS Admission](#mbs-admission) | ระบบรับสมัครนิสิตออนไลน์ | PHP, MySQL |
| [AI Agent Security Gateway](#ai-agent-security-gateway) | ระบบความปลอดภัยสำหรับ AI Agent | Python, FastAPI, PostgreSQL |
| [SatiSOC](#satisoc) | ระบบตรวจจับการโจมตีที่มี AI ช่วยสืบสวน | Python, FastAPI, PostgreSQL |
| [OrgXen AI](#orgxen-ai) | Digital Twin ขององค์กร | Python, React, PostgreSQL |
| [JATTOE](#jattoe) | เว็บจัดสเปกคอมพิวเตอร์ | React, TypeScript, PHP |
| [MSU Career Atlas](#msu-career-atlas) | แดชบอร์ดข้อมูลหลักสูตร | HTML, CSS, JavaScript |

---

## MBS Smart Repair

**ระบบแจ้งซ่อมผ่าน LINE** ผู้ใช้แจ้งซ่อมและติดตามงานได้จาก LINE ส่วนเจ้าหน้าที่จัดการงานทั้งหมดผ่านเว็บเดียว

![หน้าจัดการงานแจ้งซ่อม](images/smart-repair.jpg)

- แจ้งซ่อมและติดตามสถานะผ่าน LINE
- มอบหมายงานให้ช่างผ่านเว็บ
- ดูรายงานงานซ่อมและบันทึกการเข้าสู่ระบบ

**เทคโนโลยี:** `Node.js` `Express` `MariaDB` `LINE Messaging API`

---

## MBS Admission

**ระบบรับสมัครนิสิตออนไลน์** รองรับทั้งผู้สมัครเรียนและเจ้าหน้าที่ที่ดูแลใบสมัคร

![หน้าสมัครเรียนออนไลน์ของ MBS Admission](images/mbs-admission.jpg)

- กรอกใบสมัครออนไลน์
- ตรวจสอบสถานะการสมัคร
- จัดการใบสมัครผ่านหน้าสำหรับเจ้าหน้าที่

**เทคโนโลยี:** `PHP` `MySQL`

---

## AI Agent Security Gateway

**ด่านตรวจระหว่าง AI Agent กับเครื่องมือที่มันใช้** ลดความเสียหายเมื่อ AI ถูกหลอกด้วยคำสั่งที่ซ่อนอยู่ในเอกสาร

![หน้าอนุมัติเมื่อ AI ขอส่งข้อมูลลูกค้าออกนอกองค์กร](images/agent-gateway.png)

- ออกแบบ Gateway ที่ตรวจตัวตน สิทธิ์ และ policy ของทุกคำขอ แล้วอนุญาต ปฏิเสธ หรือให้คนอนุมัติ
- ทำหน้าเว็บให้ผู้อนุมัติเห็นว่า AI จะส่งอะไร ถึงใคร และอ่านข้อมูลลับหรือเอกสารจากคนนอกมาหรือไม่
- แยก network ให้ AI เรียกเครื่องมือได้ผ่าน Gateway เท่านั้น
- ปิดบังข้อมูลลับตามรูปแบบที่รู้จัก และเก็บ audit log ที่ตรวจได้ว่าถูกแก้หรือไม่
- ทดสอบโจมตี 29 กรณี เกิดผล 20 กรณีเมื่อไม่มีระบบ และ 0 กรณีเมื่อมีระบบและผู้อนุมัติตัดสินถูก

**เทคโนโลยี:** `Python` `FastAPI` `PostgreSQL` `JavaScript` `Docker` `Ollama`

---

## SatiSOC

**ระบบเฝ้าระวังความปลอดภัย (SOC) ใน lab** ตรวจจับการโจมตีจาก log ของ Linux ให้ AI ช่วยสืบสวน แล้วบล็อกผู้โจมตีหลังมีคนอนุมัติเท่านั้น

![หน้า incident ที่พบการสแกนพอร์ตและเดารหัสผ่าน](images/satisoc.png)

- รวบรวม log จาก Linux และตรวจจับการโจมตีด้วยกฎ 8 ข้อ ซึ่งทำงานได้แม้ AI ล่ม
- ให้ AI ที่รันในเครื่องสรุปเหตุการณ์และเสนอวิธีตอบสนอง โดยต้องอ้างหลักฐานจาก log จริง
- แบ่งสิทธิ์ผู้ใช้ มีขั้นตอนอนุมัติ และเก็บ audit log ที่ตรวจได้ว่าถูกแก้หรือไม่
- พบการโจมตี 399 จาก 400 ครั้งในข้อมูลจำลองที่สร้างเอง แต่การเดารหัสแบบช้าใน lab ยังตรวจไม่พบ

**บทบาท:** กำหนดขอบเขตและกฎความปลอดภัย ทดลองใช้ และอนุมัติงานทีละขั้น โดยใช้ Claude Code ช่วยเขียนโค้ด\
**เทคโนโลยี:** `Python` `FastAPI` `PostgreSQL` `LangGraph` `Ollama` `Docker` `nftables`

---

## OrgXen AI

**ต้นแบบ Digital Twin ขององค์กร** แสดงให้เห็นล่วงหน้าว่าหากงานหนึ่งหยุดชะงัก จะส่งผลกระทบต่อส่วนใดขององค์กร

![ผังองค์กร 3 มิติเมื่องานหนึ่งล้มเหลว](images/orgxen-digital-twin.jpg)

- แสดงผังองค์กรแบบ 3 มิติ
- จำลองเหตุการณ์ คำนวณผลกระทบ และค้นหาคอขวด
- ใช้ผู้ช่วย AI ที่ทำงานภายในเครื่อง เสนอแผนกู้คืนให้ผู้รับผิดชอบอนุมัติ

**เทคโนโลยี:** `Python` `FastAPI` `React` `TypeScript` `Three.js` `PostgreSQL` `Docker`

---

## JATTOE

**เว็บจัดสเปกคอมพิวเตอร์และออกแบบโต๊ะคอม 3 มิติ** ช่วยตรวจสอบความเข้ากันได้ของชิ้นส่วนและเห็นภาพรวมก่อนตัดสินใจซื้อ

![หน้าจัดสเปกคอม](images/jattoe-pc-builder.jpg)

- ตรวจสอบความเข้ากันได้ของซ็อกเก็ตซีพียู ชนิดแรม ขนาดเคส และกำลังไฟ
- จัดวางอุปกรณ์และโต๊ะคอมในห้อง 3 มิติ
- วางแผนงบประมาณ

**เว็บไซต์:** [jattoe.com](https://jattoe.com)\
**เทคโนโลยี:** `React` `TypeScript` `Three.js` `PHP` `GitHub Actions`

---

## MSU Career Atlas

**แดชบอร์ดเปรียบเทียบหลักสูตรกับตลาดงาน** แสดงให้เห็นว่ารายวิชาในหลักสูตรสอดคล้องกับทักษะที่ตลาดงานต้องการเพียงใด

[![หน้าภาพรวม Career Atlas](images/career-atlas.jpg)](https://anapatjjn.github.io/msu-career-atlas/)

- เปรียบเทียบ 51 รายวิชา กับ 28 ทักษะ และ 20 ตำแหน่งงาน
- ใช้ข้อมูลจากหลักสูตร O*NET, JobsDB และ JobThai

**เว็บไซต์:** [anapatjjn.github.io/msu-career-atlas](https://anapatjjn.github.io/msu-career-atlas/)\
**เทคโนโลยี:** `HTML` `CSS` `JavaScript`

---

## ทักษะ

| ด้าน | รายละเอียด |
|---|---|
| IT Support | แก้ปัญหาคอมพิวเตอร์ โน้ตบุ๊ก และปรินเตอร์ ติดตั้งโปรแกรม Office 365 |
| Network | พื้นฐาน TCP/IP, DHCP, ตั้งค่า router |
| System | Windows, PowerShell, Linux, SSH, Docker, Portainer |
| Front-end | HTML, CSS, JavaScript, TypeScript, React, Three.js |
| Back-end | Node.js (Express), PHP, Python (FastAPI), LINE Messaging API |
| Database | MySQL, MariaDB, PostgreSQL |
| Tools | Git, GitHub Actions |

<sub>ภาพหน้าจอใช้ข้อมูลสมมติ ยกเว้น MSU Career Atlas ที่ใช้ข้อมูลตลาดงานจริง โปรเจกต์ที่ไม่มีลิงก์ซอร์สโค้ดเป็น repository ส่วนตัว</sub>
