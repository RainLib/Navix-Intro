<p align="center">
  <img src="assets/navix-icon.png" alt="NaviX logo" width="112" />
</p>

<h1 align="center">NaviX</h1>

**ทุกแอป หนึ่งคีย์บอร์ด** NaviX คือระบบนำทางแบบ keyboard-first สำหรับ macOS โดยใส่ป้ายสั้นให้ตัวควบคุมที่มองเห็น ค้นหาอินเทอร์เฟซตามชื่อ ควบคุมพื้นที่เลื่อน และใช้ Universal Grid เมื่อแอปไม่เปิดเผยตัวควบคุม

[English (ค่าเริ่มต้น)](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **ไทย** · [Tiếng Việt](README.vi.md) · [Deutsch](README.de.md) · [ภาษาอื่น](README.md#navix)

## ทดลองฟรี

- macOS 13+ บน Apple silicon และ Intel
- ทดลองฟรี 7 วัน ไม่ต้องใช้บัตร
- เริ่มเมื่อเปิดใช้งานออนไลน์ครั้งแรกบน Mac เครื่องนี้
- ซื้อครั้งเดียวหลังทดลอง

[ดาวน์โหลดรุ่นล่าสุด](https://navix.rainlib.com/download) · [เปิดเว็บไซต์ผลิตภัณฑ์](https://navix.rainlib.com)

<p align="center">
  <img src="assets/demos/labels.webp" alt="NaviX Labels demo" width="960" />
</p>

## คำสั่งแรก

1. เปิด NaviX และอนุญาต **Accessibility** กับ **Input Monitoring**
2. กด `⇧⌘Space` ในแอปใดก็ได้เพื่อแสดงป้ายกำกับ
3. พิมพ์ป้ายกำกับ ใช้ `Return` / `Space` เพื่อยืนยัน และ `Esc` เพื่อปิด

## ปุ่มลัดเริ่มต้น

| เป้าหมาย | ปุ่มลัด | การทำงาน |
| --- | --- | --- |
| แสดงป้าย | `⇧⌘Space` | แสดงป้ายบนตัวควบคุมในหน้าต่างปัจจุบัน |
| ค้นหา | `⇧⌘F` | ค้นหาตัวควบคุมตามชื่อ |
| เลื่อน | `⇧⌘J` | เลือกและควบคุมพื้นที่เลื่อน |
| Universal Grid | `⇧⌘K` | เข้าถึงทุกพิกัด |
| วงล้อแอป | `⇧⌘A` | เปิดหรือสลับแอปที่ปักหมุด |

### ปุ่มภายในโหมด

- **ป้าย:** พิมพ์ป้าย ใช้ `↑` / `↓` หรือ `Control-N` / `Control-P`; `Return` / `Space` ยืนยัน; `Esc` ยกเลิก
- **ค้นหา:** พิมพ์ชื่อแล้วกด `Return`; `/` เปิดค้นหาจากป้าย; `Tab` / `Shift-Tab` สลับจอ
- **เลื่อน:** `H J K L`, `U D`, `gg` / `G`; `Shift` เร่งความเร็ว; `Tab` หรือ `1–9/0` เปลี่ยนพื้นที่
- **กริด:** พิมพ์ได้สูงสุดสามตัวอักษร; `Backspace` ย้อนหนึ่งระดับ; `Return` / `Space` คลิกกึ่งกลาง
- **การกระทำ:** กด `;` ในโหมดป้ายเพื่อเลือกคลิกขวา ดับเบิลคลิก Command-click หรือชุดคลิก

เปลี่ยนปุ่มลัดได้ในการตั้งค่า และชุดที่ขัดแย้งกันจะถูกปฏิเสธ

## การทำงานและความเป็นส่วนตัว

NaviX ให้ความสำคัญกับ macOS Accessibility และรวมตัวควบคุม Chromium ที่มองเห็น รองรับ Mission Control, Dock, Space เต็มหน้าจอ และหลายจอ หากไม่พบตัวควบคุม Universal Grid จะเปิดอัตโนมัติ การนำทางปกติประมวลผลใน Mac

[ความเป็นส่วนตัว](PRIVACY.md) · [ความปลอดภัย](SECURITY.md)

## เกี่ยวกับคลังนี้

Navix-Intro มีเฉพาะข้อมูลผลิตภัณฑ์สาธารณะ คู่มือผู้ใช้ และแม่แบบ Issue เท่านั้น ซอร์สเว็บไซต์ ระบบชำระเงิน บริการทดลองใช้และใบอนุญาต โค้ดลงนาม ข้อมูลรับรอง และงานภายในจะอยู่ในคลังโครงการ NaviX ที่แยกจากคลังแนะนำนี้

## ข้อเสนอแนะ

[รายงานข้อผิดพลาด](https://github.com/RainLib/NaviX-Intro/issues/new?template=bug_report.yml) · [เสนอฟีเจอร์](https://github.com/RainLib/NaviX-Intro/issues/new?template=feature_request.yml) · [ดู Issue ทั้งหมด](https://github.com/RainLib/NaviX-Intro/issues)

โปรดอ่าน [CONTRIBUTING.md](CONTRIBUTING.md) ก่อนเปิด Issue อย่ารายงานช่องโหว่ต่อสาธารณะ ให้ทำตาม[นโยบายความปลอดภัย](SECURITY.md)ของ NaviX รุ่น macOS อยู่ระหว่างตรวจสอบก่อนเปิดตัว และรุ่น Windows กำลังพัฒนา
