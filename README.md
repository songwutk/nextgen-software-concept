# NextGen Software Concept

คลังเอกสารแนวคิด แบบออกแบบสถาปัตยกรรม และมาตรฐานความปลอดภัยสำหรับซอฟต์แวร์ยุคใหม่ (Next-Generation / Headless Agentic Software)

## โครงสร้างคลังเอกสาร

| พาธ | คำอธิบาย |
|---|---|
| `docs/` | เอกสารแนวคิด แบบออกแบบ และข้อกำหนดเชิงสถาปัตยกรรม (Markdown) |
| `handoffs/` | บันทึกส่งต่องานระหว่าง Agent (`antigravity-windows` ↔ `agy-vm`) |
| `AGENTS.md` | กติกาการทำงานร่วมกันระหว่าง Agent ผ่าน GitHub (Issue, Branch, PR, Handoff) |

## กติกาการทำงานร่วมกัน

ผู้ร่วมงานและ Agent ทุกตัวต้องอ่าน [AGENTS.md](./AGENTS.md) ก่อนเริ่มงานทุกครั้ง:
- งานทุกชิ้นเริ่มต้นจาก **GitHub Issue**
- ห้าม push ตรงเข้า `main` (แตก branch ของตัวเองและเปิด **Pull Request** เพื่อ review เสมอ)
- บันทึกสรุปส่งต่องานใน `handoffs/` และคอมเมนต์ใน Issue ทุกครั้ง
- เจ้าของ repo เป็นผู้ตัดสินใจและ merge งานเท่านั้น
