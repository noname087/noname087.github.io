# noname087.github.io

หน้ารวมเครื่องมือทั้งหมดของ noname087 เปิดได้ที่ https://noname087.github.io/

แบ่งเป็น 4 โซน:

| โซน | เครื่องมือ |
|---|---|
| A คลังสินค้าและขนส่ง | CFT Calculator, Modul Code Studio, QR Label Maker, NAPS Supplier Guide |
| B เอกสาร | Invoice Generator A4, Resume Desk, Thai PDF Studio |
| C การเงิน | SmartSlip, บันทึกรายรับ–รายจ่ายสำหรับกิจกรรม, GlobalQuant Terminal |
| D เรียนรู้ | Excel Office & Factory Pro, English for Beginners, OmniSci |

มีช่องค้นหา กดเลือกโซนเพื่อดูเฉพาะหมวด และสลับภาษาไทย/อังกฤษได้

## เพิ่มเครื่องมือใหม่

แก้ไฟล์ `index.html` แล้วเพิ่มรายการในตัวแปร `TOOLS`:

```js
{ zone: "A", repo: "ชื่อ-repo", name: "ชื่อที่แสดง",
  th: "คำอธิบายภาษาไทย", en: "English description" },
```

ลิงก์ "เปิดใช้งาน" จะชี้ไปที่ `https://noname087.github.io/ชื่อ-repo/` ให้อัตโนมัติ ส่วนเครื่องมือที่ต้องรันบนเซิร์ฟเวอร์ ให้ใส่ `server: true` พร้อม `noteTh` และ `noteEn` เพื่อแสดงแค่ปุ่ม "ดูโค้ด"
