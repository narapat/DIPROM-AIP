# DIPROM-AIP

## เป้าหมายโครงการ (Project Goal)

DIPROM-AIP คือโครงการคิดค้น วิเคราะห์ และออกแบบ (Ideate, Analysis, Design) ซอฟต์แวร์แบบบริการ (Software as a Service: SaaS) ที่สอดคล้องกับหลักสูตรอบรมเชิงปฏิบัติการ (Workshop) ของกรมส่งเสริมอุตสาหกรรม (Department of Industrial Promotion: DIPROM)

เพื่อช่วยผู้ประกอบการขนาดกลางและขนาดย่อม (SME) และเกษตรกร (Farmer) ไทย ในการวางแผนและบริหารธุรกิจ ครอบคลุมตั้งแต่
- การวิเคราะห์สถานะธุรกิจ (Business Diagnosis)
- การค้นหาโอกาสและสินค้าใหม่ (New Product Opportunities)
- การตลาดและการสร้างแบรนด์ (Marketing & Branding)
- การบริหารการดำเนินงาน (Operations)
- การเงินและการขอสินเชื่อหรือแหล่งทุน (Finance & Funding)

ผู้ใช้งานหลักเป็นคนไทย จึงออกแบบให้ใช้ภาษาไทยเป็นหลัก (Thai-first) และใช้งานบนมือถือได้สะดวก (Mobile-friendly)

## สถานะปัจจุบัน (Current Status)

อยู่ในช่วงศึกษาแนวคิดและออกแบบเบื้องต้น ยังไม่มีการเขียนโค้ด (No code yet)

## โครงสร้างเอกสาร (Repository Contents)

| ที่อยู่ไฟล์ (Path) | เนื้อหา |
|---|---|
| `source-material/agenda-scans/` | ภาพสแกนกำหนดการอบรม 3 วัน หลักสูตร "พัฒนาผู้ประกอบการเกษตรอุตสาหกรรม" (2–4 ธ.ค. 2569 จ.ลพบุรี) |
| `source-material/DIPROM-AI-AgriIndustry.pdf` | ใบงาน (Worksheet) 30 หน้าของการอบรม 15 แผ่น หน้าหน้าเป็นแบบฟอร์ม หน้าหลังตอบทีละข้อ พร้อมกล่องข้อความถาม AI |
| `docs/workshop-feature-mapping.md` | ใบงานจริง 15 แผ่นกับฟีเจอร์ (Feature) ของ SaaS, จุดที่ต่างจากกำหนดการ, การไหลของข้อมูลข้ามใบงาน และเคสสอน "สุขใจ" |
| `docs/government-platform-scan.md` | สำรวจซอฟต์แวร์และแพลตฟอร์มภาครัฐสำหรับ SME และเกษตรกร พร้อมช่องว่างและจุดยืนของ SaaS |
| `docs/personas.md` | กลุ่มผู้ใช้เป้าหมาย (Persona) 3 กลุ่ม: วิสาหกิจชุมชน ผู้ประกอบการแปรรูปรายย่อย และทายาทเกษตรรุ่นใหม่ |
| `docs/mvp-modules-and-ux.md` | โมดูลของ MVP, ประสบการณ์ใช้งานสำหรับป้าสมใจ และตาราง User Story (JTBD) ที่ลิงก์ไปยัง GitHub Issues |
| `docs/ai-suggestion-guardrails.md` | การกำกับ AI Suggestion ให้ทุกคำแนะนำมีแหล่งที่มาจริง (Grounded AI) |
| `docs/sustainability-esg-eudr-carbon.md` | การออกแบบ ESG, EUDR และคาร์บอนฟุตพริ้นต์ พร้อมแหล่งอ้างอิง |
| `docs/architecture/` | เอกสารสถาปัตยกรรมตาม TOGAF: วิสัยทัศน์ ธุรกิจ (Business) ข้อมูล (Data, PostgreSQL) แอปพลิเคชัน (Application) และเทคโนโลยี (Technology) พร้อมแผนภาพ Mermaid |
| `.github/ISSUE_TEMPLATE/user-story.yml` | แบบฟอร์ม Issue สำหรับ User Story (JTBD) |
