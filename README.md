<div align="center">

# EduLauncher

รวมโปรแกรม Edu ไว้ในหน้าต่างเดียวสำหรับ Windows

[![Release](https://img.shields.io/github/v/release/kackker/edu-launcher-downloads?label=release)](https://github.com/kackker/edu-launcher-downloads/releases/latest)
[![Windows x64](https://img.shields.io/badge/Windows-x64-2563EB)](https://github.com/kackker/edu-launcher-downloads/releases/latest)

[ดาวน์โหลดรุ่นล่าสุด](https://github.com/kackker/edu-launcher-downloads/releases/latest) · [เว็บไซต์ Eduinthai](https://eduinthai.com/) · [Facebook](https://www.facebook.com/eduinthaicom/)

</div>

## EduLauncher ใช้ทำอะไร

EduLauncher ช่วยค้นหา เปิด และตรวจสอบรุ่นของโปรแกรม Edu จากหน้าต่างเดียว เหมาะกับเครื่องที่ใช้โปรแกรมหลายตัวและต้องการดูว่ามีรุ่นใหม่ให้ดาวน์โหลดหรือไม่

- ดูชื่อ รายละเอียด ไอคอน และสถานะการติดตั้งของแต่ละโปรแกรม
- ตรวจ Release จากช่องดาวน์โหลดสาธารณะของแต่ละโปรแกรม เมื่อพบ MSI ที่รองรับ ผู้ใช้เลือกดาวน์โหลดและยืนยันการติดตั้งได้
- ตรวจรุ่นของ EduLauncher เอง หากตัวที่ใช้อยู่ไม่ผ่านเงื่อนไขการอัปเดตอัตโนมัติ ให้ดาวน์โหลด MSI แล้วติดตั้งด้วยตนเอง
- ดูผลการตรวจว่าเป็นรุ่นล่าสุด มีรุ่นใหม่ ยังไม่มี Release หรือตรวจช่องดาวน์โหลดไม่ได้ตามผลที่ได้รับจริง
- ใช้ MCP แบบ local stdio เพื่ออ่านรายการโปรแกรมและสถานะที่ตรวจพบ ผ่านคำสั่ง `EduLauncher.exe --mcp` ข้อมูลที่ส่งกลับไม่รวมพาธติดตั้งและลิงก์ซอร์สส่วนตัว

รายการที่แสดงในรุ่น 0.20.6 ได้แก่ EduPresent, EduDocument, EduSheet, EduPdf, EduCut, EduPhoto และ Eduinthai Pro แต่ละช่องมีสถานะ Release ของตนเอง การมีชื่อในรายการไม่ได้หมายความว่ามี MSI ให้ติดตั้งแล้วทุกโปรแกรม

Eduinthai Pro มีช่อง Release ของตนเอง หาก Release มีเฉพาะ EXE และไม่มี MSI ที่รองรับ Launcher จะแสดงทางไปยังหน้า Release ให้ผู้ใช้ตรวจสอบไฟล์จากผู้เผยแพร่

## ดาวน์โหลด Windows

รุ่นที่เผยแพร่ในขณะปรับปรุงหน้านี้คือ **0.20.6** สำหรับ Windows x64

| ไฟล์ | ใช้สำหรับ |
| --- | --- |
| [EduLauncher-0.20.6-windows-x64.msi](https://github.com/kackker/edu-launcher-downloads/releases/download/v0.20.6/EduLauncher-0.20.6-windows-x64.msi) | ตัวติดตั้ง EduLauncher |
| [SHA256SUMS.txt](https://github.com/kackker/edu-launcher-downloads/releases/download/v0.20.6/SHA256SUMS.txt) | ค่า SHA-256 ของตัวติดตั้ง |

[อ่านบันทึก Release 0.20.6](https://github.com/kackker/edu-launcher-downloads/releases/tag/v0.20.6) หรือ [ดู Release ทั้งหมด](https://github.com/kackker/edu-launcher-downloads/releases)

## ความต้องการระบบ

- Windows แบบ 64 บิต (x64) สำหรับ MSI รุ่นนี้
- อินเทอร์เน็ตสำหรับตรวจ Release และดาวน์โหลดโปรแกรมหรืออัปเดต
- Windows Installer สำหรับติดตั้ง MSI การติดตั้งให้ผู้ใช้ทุกคนอาจต้องได้รับสิทธิ์ผู้ดูแลระบบ

ยังไม่มี MSI x86 หรือ ARM64 ใน Release 0.20.6 และยังไม่มีผลทดสอบติดตั้งเคียง ArtCraft บนเครื่องแยก

## ตรวจไฟล์ก่อนติดตั้ง

ดาวน์โหลด MSI และ `SHA256SUMS.txt` จาก Release เดียวกัน เปิด PowerShell ในโฟลเดอร์ที่ดาวน์โหลด แล้วคำนวณค่าไฟล์

```powershell
Get-FileHash -Algorithm SHA256 .\EduLauncher-0.20.6-windows-x64.msi
```

เปรียบเทียบค่า `Hash` กับบรรทัดชื่อ MSI ใน `SHA256SUMS.txt` ค่า SHA-256 ของรุ่น 0.20.6 ที่ตรวจสอบแล้วคือ

```text
1E51B7BAE550DDBF72D6B52AE488E8D08538DAD4B0BE12AE8F647E4402F472BB
```

หากค่าไม่ตรงกัน ให้ดาวน์โหลดใหม่จากหน้า Release และหลีกเลี่ยงการเปิดไฟล์นั้น ค่าแฮชช่วยตรวจว่าไฟล์ตรงกับรายการที่เผยแพร่ รุ่นนี้ไม่มีลายเซ็น Authenticode จึงอาจมีคำเตือนจาก Windows โปรดตรวจแหล่งที่มาและนโยบายของเครื่องก่อนดำเนินการ

## ติดตั้งและอัปเกรด

1. ปิด EduLauncher ที่เปิดอยู่และสำรองข้อมูลที่ต้องการเก็บก่อนเปลี่ยนรุ่น
2. เปิด MSI ที่ตรวจ SHA-256 แล้ว เลือกติดตั้งสำหรับผู้ใช้ปัจจุบันหรือทุกคนตามที่ต้องการ
3. ตรวจโฟลเดอร์ติดตั้งและทำตามหน้าจอ Windows Installer
4. เปิด EduLauncher จาก Start Menu หลังติดตั้งเสร็จ

การอัปเกรดใช้โฟลเดอร์และขอบเขตการติดตั้งเดิมที่ Windows Installer ลงทะเบียนไว้ หากพบการติดตั้งรุ่นเก่าที่มีตัวตนซ้อนกันหรือโฟลเดอร์ของ ArtCraft ตัวติดตั้งอาจหยุดเพื่อป้องกันการเขียนทับ ควรสำรองไฟล์และตรวจสอบรายการติดตั้งก่อนดำเนินการต่อ

## ตรวจอัปเดต

เปิด EduLauncher แล้วเลือก **ตรวจหารายการอัปเดต** ผลตรวจจะแสดงชื่อโปรแกรมและสถานะ หากพบรุ่นใหม่ให้ตรวจเลขรุ่นและเลือกดำเนินการจากหน้าต่างที่แสดง

- **รุ่นล่าสุด** หมายถึงตรวจแหล่งอัปเดตแล้วและไม่พบรุ่นใหม่กว่าที่ติดตั้ง
- **ยังไม่มี Release** หมายถึงเข้าถึงช่องได้ แต่ยังไม่มีรุ่นเผยแพร่
- **ตรวจช่องไม่ได้** อาจเกิดจากช่องไม่มีอยู่ เข้าถึงไม่ได้ หรือเครือข่ายขัดข้อง ลองตรวจการเชื่อมต่อแล้วตรวจอีกครั้ง
- **มีรุ่นใหม่** ให้ตรวจเลขรุ่นและบันทึก Release ก่อนดาวน์โหลดหรือติดตั้ง

การอัปเดตตัว Launcher อัตโนมัติบน Windows ต้องใช้ตัวติดตั้งและโปรแกรมที่มีลายเซ็นผู้เผยแพร่ที่ตรวจสอบได้ รุ่น 0.20.6 ยังไม่มีลายเซ็น จึงใช้ปุ่มดาวน์โหลดและติดตั้งด้วยตนเอง

## ข้อมูลผู้พัฒนาและความช่วยเหลือ

พัฒนาโดย นายกานตพงศ์ สุวรรณทา

- [เว็บไซต์ Eduinthai](https://eduinthai.com/)
- [Facebook Eduinthai](https://www.facebook.com/eduinthaicom/)
- [หน้า Release และบันทึกการเปลี่ยนแปลง](https://github.com/kackker/edu-launcher-downloads/releases)

หากพบปัญหา โปรดตรวจรุ่น Windows เลขรุ่น EduLauncher และข้อความแจ้งเตือนก่อนติดต่อผ่านช่องทางข้างต้น หลีกเลี่ยงการส่งรหัสผ่าน token หรือข้อมูลส่วนตัว

## เครดิตและใบอนุญาต

EduLauncher ใช้ส่วนประกอบจาก [craft-launcher](https://github.com/storytold/craft-launcher) ภายใต้ [MIT](https://github.com/storytold/craft-launcher/blob/main/LICENSE-MIT) หรือ [Apache License 2.0](https://github.com/storytold/craft-launcher/blob/main/LICENSE-APACHE) ตามเงื่อนไขของแต่ละส่วน ฟอนต์ Noto Sans Thai และ Sarabun ใช้ SIL Open Font License 1.1

ไฟล์ที่ติดตั้งมี `LICENSE-MIT`, `LICENSE-APACHE`, `NOTICE`, `ATTRIBUTION.md`, `THIRD_PARTY_NOTICES.md` และใบอนุญาตฟอนต์สำหรับตรวจเครดิตและเงื่อนไขของส่วนประกอบต่าง ๆ
