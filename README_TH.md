# BLACKWOLF V3.2 — Template Unified Web

เวอร์ชันเว็บที่ประมวลผลใน Browser โดยไม่ใช้ PowerShell และไม่ใช้ Microsoft Excel COM

## สิ่งที่ปรับใน V3.2

- หน้าโหลดไฟล์รวมอยู่ในจุดเดียว ไม่แยกเป็นการ์ดรายไฟล์
- เลือกหรือลากไฟล์ทั้งหมดพร้อมกันได้
- ระบบจำแนกไฟล์จากชื่ออัตโนมัติ
- แสดงตัวอย่าง Workbook แบบ Excel พร้อม Sheet Tabs
- ดาวน์โหลดผลลัพธ์เป็น Excel เพียงไฟล์เดียว
- Sheet ที่มองเห็นมี 6 Sheet และเรียงตามไฟล์ `เช็คกรมธรรม์ต่างด้าวที่ยังไม่ออก V.2.5.3.xlsx`
  1. `Data`
  2. `ข้อมูลไม่สมบูรณ์`
  3. `Black List`
  4. `PV `
  5. `PV final`
  6. `Report`
- มี `_Audit` เป็น Sheet ซ่อนสำหรับตรวจสอบ Run
- หากไม่เลือกไฟล์ SM หรือ Blacklist ระบบจะอ่าน `ข้อมูลไม่สมบูรณ์` และ `Black List` จาก Master โดยอัตโนมัติ
- ETL จาก Sheet `ETL` ในไฟล์เช็คสถานะ ISSUE จะถูกรวมกับไฟล์ `.txt` เพิ่มเติม หากมี

## ไฟล์ที่ใช้

### Required

- Master ล่าสุด — ชื่อควรมีคำว่า `เช็คกรมธรรม์ต่างด้าวที่ยังไม่ออก` หรือ `Master`
- เช็คสถานะ ISSUE — ชื่อควรมีคำว่า `เช็คสถานะ ISSUE`
- Daily Report — ชื่อควรมีคำว่า `Daily Report` หรือ `รายงานงานประกันแรงงานต่างด้าว`
- M190 — ชื่อควรมีคำว่า `M190`, `PRD008` หรือ `Premium by Policy`

### Optional

- SM / ข้อมูลไม่สมบูรณ์
- Blacklist
- ETL `.txt` รูปแบบ `No.PropID:Policy:Group`

## วิธีเปิดใช้งาน

1. แตกไฟล์ ZIP
2. เปิด `index.html` ด้วย Chrome หรือ Microsoft Edge
3. ลากไฟล์ทั้งหมดลงในช่อง `Work Package`
4. กด `ตรวจสอบไฟล์`
5. เมื่อ Preflight ผ่าน กด `Run & Create One Excel`
6. ดาวน์โหลดผลลัพธ์จากหน้า `Combined Result`

## ขึ้น GitHub Pages

1. สร้าง GitHub Repository
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ รวม `.github/workflows/pages.yml`
3. เปิด Repository Settings → Pages
4. เลือก Source เป็น `GitHub Actions`
5. Push ไปที่ Branch `main`

## ความเป็นส่วนตัว

ไฟล์ถูกอ่านและคำนวณภายใน Browser ของผู้ใช้ ไม่มี Backend และไม่มีการอัปโหลดไฟล์ไปยัง Server

## ข้อจำกัดที่ต้องทราบ

เวอร์ชันนี้สร้าง Report และตารางสรุปด้วย JavaScript โดยตรง จึงไม่สร้างหรือ Refresh PivotCache/PivotTable จริงเหมือน Microsoft Excel Desktop แต่ค่าคำนวณ ตาราง Report สี รูปแบบ และลำดับ Sheet ถูกออกแบบให้ใกล้เคียงไฟล์ V.2.5.3

ก่อนใช้งาน Production ควร Run ชุดข้อมูลเดียวกันเทียบกับ V2.6.6.4 ในระดับ ProposalID, Status, Premium, Aging และจำนวนแต่ละกลุ่ม
