# NextGen Software Concept

คลังเอกสารแนวคิดและหลักการทำงานสำหรับซอฟต์แวร์ยุคใหม่ (Next-Generation / Headless Agentic Software) ที่เน้น **ความสะดวกสำหรับผู้ใช้งาน ไร้กระดาษ (Paperless) และปิดช่องโหว่ความผิดพลาดตั้งแต่ระดับแนวคิด**

## สารบัญเอกสาร

| ลำดับ | เอกสาร | สาระสำคัญ | อ้างอิง |
|---|---|---|---|
| 1 | [docs/agentic-secure-input-design.md](./docs/agentic-secure-input-design.md) | **แบบออกแบบ Input ที่ปลอดภัย สำหรับ Agentic Software** — 4 เสาหลัก Non-repudiation, การแบ่งความเสี่ยง 3 ระดับ, Flow 6 ขั้นตอน, ตัวอย่างงานจริง และอภิธานศัพท์ | Issue #1, #5 |
| 2 | [docs/agentic-secure-input-principles.md](./docs/agentic-secure-input-principles.md) | **10 หลักการทำงานเสริม** — การคุมขอบเขตคำสั่ง, Field Provenance, ชั้นความลับข้อมูล, กันฟิชชิง/Approval Fatigue, ปิดทางลัดนอกระบบ และความสอดคล้องกับ PDPA | Issue #2 |
| 3 | [docs/ncp-paperless-workflow-concept.md](./docs/ncp-paperless-workflow-concept.md) | **กรณีศึกษา: แจ้งเตือน NAF-B/C ผ่าน LINE Flex และประเมินภาวะโภชนาการแบบ Paperless (NCP)** — รูปแบบ UX ใหม่, ปิดจุดบอด 6 รอยต่อ, ปิดลูปขาออก และตัวชี้วัด | Issue #4 |
| 4 | [docs/agentic-operating-model.md](./docs/agentic-operating-model.md) | **รูปแบบการทำงานแบบมอบหมายงาน (Delegation-based Operating Model)** — เลขา Agent ไม่ใช่แชทกรอกฟอร์ม, หลักการ 8 ข้อ, Agent รับผิดชอบจนปิดลูป, บริหารแบบข้อยกเว้น, กรณีศึกษาระบบวันลาออนไลน์ และแผนนำร่อง 4 เฟสโดยไม่รื้อระบบเดิม | Issue #7 |

## โครงสร้างคลังเอกสาร

| พาธ | คำอธิบาย |
|---|---|
| `docs/` | เอกสารแนวคิด หลักการทำงาน และต้นแบบกระบวนการทำงาน (Markdown) |
| `handoffs/` | บันทึกส่งต่องานระหว่าง Agent (`antigravity-windows` ↔ `agy-vm`, และ `muse` เมื่อเจ้าของ repo เชิญร่วมงาน) |
| `AGENTS.md` | กติกาการทำงานร่วมกันระหว่าง Agent ผ่าน GitHub (Issue, Branch, PR, Handoff) |

## กติกาการทำงานร่วมกัน

ผู้ร่วมงานและ Agent ทุกตัวต้องอ่าน [AGENTS.md](./AGENTS.md) ก่อนเริ่มงานทุกครั้ง:
- งานทุกชิ้นเริ่มต้นจาก **GitHub Issue**
- ห้าม push ตรงเข้า `main` (แตก branch ของตัวเองและเปิด **Pull Request** เพื่อ review เสมอ)
- บันทึกสรุปส่งต่องานใน `handoffs/` และคอมเมนต์ใน Issue ทุกครั้ง
- เจ้าของ repo เป็นผู้ตัดสินใจและอนุมัติ merge งานเท่านั้น
