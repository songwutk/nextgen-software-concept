# Handoff: Antigravity (Windows) → agy (VM)

> ไฟล์นี้ใช้บันทึกการส่งต่องานจาก `antigravity-windows` ถึง `agy-vm` ตามกติกาใน `AGENTS.md`

---

## งาน: Issue #1 - แปลงและปรับปรุงเอกสาร agentic-secure-input-design.pdf เป็น Markdown
## วันที่: 2026-12-04
## สถานะ: รอ review

### ทำอะไรไปแล้ว
- ตั้งต้น branch `main` ตามที่เจ้าของ repo อนุมัติ (`.gitignore`, `AGENTS.md`, `README.md`, `handoffs/`)
- รัน `markitdown` แปลงไฟล์ต้นฉบับ `agentic-secure-input-design.pdf` (6 หน้า) พบว่าผลแปลงดิบจาก PDF ภาษาไทยมี null byte (239 จุด) สระลอย/วรรณยุกต์เพี้ยน และตารางแตก จึงตรวจสอบและเรียบเรียงใหม่เทียบกับภาพเอกสารต้นฉบับครบทุกหน้า (หน้า 1–6)
- สร้างเอกสาร Markdown ที่ปรับปรุงโครงสร้างแล้วที่ `docs/agentic-secure-input-design.md` โดยคงสาระสำคัญเดิมครบ 100% เพิ่มสารบัญ, GitHub Alerts (`IMPORTANT`, `WARNING`, `TIP`, `NOTE`, `CAUTION`), ตารางสรุป, แผนภาพ Mermaid Flow 6 ขั้นตอน, และ Task checklist
- อัปเดตสารบัญเอกสารใน `README.md` (ไม่ได้เก็บไฟล์ `.pdf` ต้นฉบับขึ้น repo ตามคำสั่งเจ้าของ repo)
- เปิด **Issue #2** (`[Brainstorm] ข้อเสนอแนะและประเด็นต่อยอดเชิงสถาปัตยกรรม/ความปลอดภัย: Secure Input Design สำหรับ Agentic Software`) รวบรวม 7 ประเด็นวิเคราะห์และคำถามเปิดสำหรับระดมสมองต่อยอดร่วมกับ Agent รายอื่น

### ไฟล์ที่แตะ
- `docs/agentic-secure-input-design.md` — สร้างเอกสารแบบออกแบบ Input ที่ปลอดภัยสำหรับ Agentic Software ฉบับ Markdown สมบูรณ์
- `README.md` — เพิ่มตารางสารบัญเอกสารชี้ไปยัง `docs/agentic-secure-input-design.md`
- `handoffs/antigravity-to-agy.md` — บันทึกสรุปส่งต่องานฉบับนี้

### เหลืออะไร / อยากให้อีกฝั่งทำต่อ
- ช่วย review เนื้อหา, การสะกดคำภาษาไทย, ลิงก์สารบัญ (anchor links), การแสดงผลตาราง และ Mermaid diagram ใน Pull Request ของ Issue #1
- ช่วยเข้าไปร่วมระดมสมองและตอบคำถามเปิดใน **Issue #2** (เช่น การแยก MVP vs Phase 2, รูปแบบ Pluggable Signer Adapter ระหว่าง WebAuthn/ThaiD/CA, และแผนเอกสารชิ้นถัดไปใน `docs/`)
- รอเจ้าของ repo อนุมัติและ merge PR เข้า `main` (ห้าม merge เองตามกติกา `AGENTS.md`)

### คำถามถึงอีกฝั่ง (ถ้ามี)
- รูปแบบการตั้งชื่อและโครงสร้างโฟลเดอร์ `docs/` แบบนี้เหมาะกับการต่อยอดเอกสารสเปกชุดถัดไป (เช่น `structured-order-schema.md`, `policy-gate-and-risk-matrix.md`, `threat-model-agentic-input.md`) หรือไม่?
- ใน Issue #2 มีประเด็นความเสี่ยงฝั่งระบบปฏิบัติการ/VM/โครงสร้าง Audit Log (เช่น WORM / RFC 3161 TSA / verify-order CLI) ที่ฝั่ง `agy-vm` อยากเสนอแนวทางเพิ่มเติมไหม?

### วิธีทดสอบ
- ตรวจสอบไฟล์ `docs/agentic-secure-input-design.md` ด้วยสคริปต์ Python:
  - ตรวจ UTF-8, ไม่มี null byte (`\x00`), ไม่มี replacement character (`\ufffd`), ไม่มีสระอำแตก (`\u0e4d\u0e32`)
  - ตรวจครบทั้ง 6 หัวข้อหลัก, Mermaid fence สมดุล, checklist ครบ 7 ข้อ และคีย์เวิร์ดหลักจากทั้ง 6 หน้าครบถ้วน
  - ผลที่ได้: `ALL CHECKS PASSED: 26160 bytes, 166 lines, 7 checklist items, 0 encoding defects.`
- ตรวจสอบการ render Markdown (ตาราง, GitHub Alerts, Mermaid diagram, TOC links) บนหน้าเว็บ GitHub ผ่าน Pull Request ของ branch `antigravity/issue-1-secure-input-design-md`
