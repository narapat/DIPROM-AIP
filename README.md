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

อยู่ในช่วงศึกษาแนวคิดและออกแบบ (Ideation, Spec & Design) ยังไม่มีการเขียนโค้ด (No code yet)

**สิ่งที่ตัดสินแล้ว** ✅
- ผู้ใช้หลัก (Primary Persona) คือ **ป้าสมใจ ประธานวิสาหกิจชุมชน** ที่กรอกข้อมูลเอง ดู [personas.md](docs/personas.md)
- **MVP แรกเน้นธุรกิจขายสินค้า** ธุรกิจบริการไว้ MVP ถัดไป แต่ออกแบบให้ขยายได้ (AD10) ดู [architecture/README.md](docs/architecture/README.md) หัวข้อ 5
- ฐานข้อมูลหลักคือ **PostgreSQL** (AD1)
- **AI ทุกคำแนะนำต้องมีที่มา** ตามกฎ G1–G13 ใน [ai-suggestion-guardrails.md](docs/ai-suggestion-guardrails.md)
- ออกแบบตาม **ใบงานจริง 15 แผ่น** ของการอบรม ดู [workshop-feature-mapping.md](docs/workshop-feature-mapping.md)
- **สร้างภาพและวิดีโอด้วยแม่แบบ + ข้อมูลในระบบ** ใช้ AI เฉพาะส่วนตกแต่ง ภาพจากแม่แบบอยู่ใน MVP 1 (AD12) ดู [media-studio.md](docs/media-studio.md)
- **มือถือจอเล็กก่อน ไม่ต้องพิมพ์ ไม่ต้องมีอีเมล** ตามปัญหาที่เห็นในห้องอบรมจริง (AP10) ดู [mvp-modules-and-ux.md](docs/mvp-modules-and-ux.md) หัวข้อ 4.4

**ยังไม่ตัดสิน** ⚠️ ใครเป็นผู้จ่ายเงิน (ผู้ใช้หรือหน่วยงานรัฐ)

**ติดตามงาน:** User Story (JTBD) 45 เรื่องอยู่ใน [GitHub Issues](https://github.com/narapat/DIPROM-AIP/issues?q=is%3Aissue+label%3Atype%3Auser-story) (#4–#48) จัดลำดับ P0/P1/P2 ตารางรวมอยู่ใน [mvp-modules-and-ux.md](docs/mvp-modules-and-ux.md) หัวข้อ 5

## โครงสร้างเอกสาร (Repository Contents)

| ที่อยู่ไฟล์ (Path) | เนื้อหา |
|---|---|
| `source-material/agenda-scans/` | ภาพสแกนกำหนดการอบรม 3 วัน หลักสูตร "พัฒนาผู้ประกอบการเกษตรอุตสาหกรรม" (2–4 ธ.ค. 2569 จ.ลพบุรี) |
| `source-material/DIPROM-AI-AgriIndustry.pdf` | ใบงาน (Worksheet) 15 แผ่น 30 หน้าของการอบรม ด้านหน้าเป็นแบบฟอร์มพร้อมกล่องข้อความถาม AI ด้านหลังตอบเองทีละข้อ (ต้นฉบับข้อความและฉบับเฉลยของวิทยากรไม่ได้เก็บใน repo ตามที่ Pat ตัดสิน) |
| `docs/workshop-feature-mapping.md` | ใบงานจริง 15 แผ่นกับฟีเจอร์ (Feature) ของ SaaS, จุดที่ต่างจากกำหนดการ, การไหลของข้อมูลข้ามใบงาน และเคสสอน "สุขใจ" |
| `docs/government-platform-scan.md` | สำรวจซอฟต์แวร์และแพลตฟอร์มภาครัฐสำหรับ SME และเกษตรกร พร้อมช่องว่างและจุดยืนของ SaaS |
| `docs/personas.md` | กลุ่มผู้ใช้เป้าหมาย (Persona) 3 กลุ่ม: วิสาหกิจชุมชน (ผู้ใช้หลัก) ผู้ประกอบการแปรรูปรายย่อย และทายาทเกษตรรุ่นใหม่ พร้อมเคสอ้างอิง "สุขใจ" |
| `docs/mvp-modules-and-ux.md` | โมดูลของ MVP, ประสบการณ์ใช้งานสำหรับป้าสมใจ และตาราง User Story (JTBD) ที่ลิงก์ไปยัง GitHub Issues |
| `docs/media-studio.md` | สตูดิโอภาพและวิดีโอ (M10): ภาพจากแม่แบบ ตกแต่งรูปสินค้าจริง โลโก้ วิดีโอสไลด์ กติกา ต้นทุน และโควตา |
| `docs/ai-suggestion-guardrails.md` | การกำกับ AI Suggestion ให้ทุกคำแนะนำมีแหล่งที่มาจริง (Grounded AI) กฎ G1–G13 ที่มาจากกติกาในใบงาน |
| `docs/sustainability-esg-eudr-carbon.md` | การออกแบบ ESG, EUDR และคาร์บอนฟุตพริ้นต์ พร้อมแหล่งอ้างอิง |
| `docs/architecture/` | เอกสารสถาปัตยกรรมตาม TOGAF: วิสัยทัศน์ ธุรกิจ (Business) ข้อมูล (Data, PostgreSQL) แอปพลิเคชัน (Application) และเทคโนโลยี (Technology) พร้อมแผนภาพ Mermaid · มีสำเนาใน [Google Doc v3](https://docs.google.com/document/d/1Z8XMMytRavBzOQ_xPZQlhypjeBtH0fqBt2mIwksqx1w/edit) (GitHub เป็นต้นฉบับ) |
| `.github/ISSUE_TEMPLATE/user-story.yml` | แบบฟอร์ม Issue สำหรับ User Story (JTBD) |
