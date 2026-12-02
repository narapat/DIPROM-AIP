# สถาปัตยกรรมเทคโนโลยีและโครงสร้างพื้นฐาน (Technology / Infrastructure Architecture) · TOGAF ระยะ D

_ฉบับร่างแรก 2 ธ.ค. 2569 · กลับไป [สารบัญ](README.md)_

**สัญลักษณ์:** ✅ = มีที่มาจากเอกสารในโครงการหรือ Pat ตัดสินแล้ว · ⚠️ = สมมติฐานหรือข้อเสนอ

## สรุปสั้น (TL;DR)

- เสนอใช้ **คลาวด์ที่มีศูนย์ข้อมูลในกรุงเทพฯ** ⚠️ เพื่อให้ข้อมูลเกษตรกรอยู่ในประเทศ (PDPA และงานภาครัฐ) และใช้ **บริการจัดการ (Managed Service)** ให้มากที่สุดเพราะทีมเล็ก
- โครงพื้นฐาน: **คอนเทนเนอร์แบบไม่ต้องดูแลเครื่อง (Serverless Container) 2 บริการ** (API + Worker) · **PostgreSQL แบบจัดการ** พร้อม pgvector และ PostGIS ✅ · **Object Storage** · **CDN** สำหรับหน้า LIFF
- แยกสภาพแวดล้อม **dev / staging / prod** สร้างด้วยโค้ด (Infrastructure as Code) และติดตั้งผ่าน GitHub Actions
- ค่าใช้จ่ายช่วง MVP ประเมินคร่าว ๆ **หลักพันถึงหมื่นต้น ๆ บาทต่อเดือน** ⚠️ ส่วนที่แพงที่สุดน่าจะเป็นค่า LLM ไม่ใช่เซิร์ฟเวอร์

---

## 1. แผนภาพการติดตั้ง (Deployment Diagram)

```mermaid
flowchart TB
    USER["📱 มือถือผู้ใช้<br/>แอป LINE"]
    STAFF["💻 เจ้าหน้าที่ / ผู้ดูแลเนื้อหา"]
    LINEP["LINE Platform"]

    subgraph CLOUD["คลาวด์ ภูมิภาคกรุงเทพฯ ⚠️"]
        CDN["CDN + WAF<br/>ไฟล์หน้าเว็บ LIFF และหลังบ้าน"]
        LB["Load Balancer<br/>HTTPS / TLS"]
        subgraph VPC["เครือข่ายส่วนตัว (VPC)"]
            subgraph PUB["Subnet สาธารณะ"]
                LB
            end
            subgraph PRIV["Subnet ส่วนตัว"]
                API["API + Webhook<br/>Container ×2+ (ขยายอัตโนมัติ)"]
                WK["Worker<br/>Container ×1+"]
                PG[("PostgreSQL แบบจัดการ<br/>Primary + Standby คนละโซน<br/>pgvector, PostGIS")]
            end
        end
        OBJ[("Object Storage<br/>เข้ารหัส, ลิงก์หมดอายุ")]
        SEC["ที่เก็บความลับ<br/>Secrets Manager / KMS"]
        MON["Log / Metrics / Alert"]
        BAK[("สำรองข้อมูล<br/>PITR + สำเนาข้ามโซน")]
    end
    LLM["ผู้ให้บริการ LLM / OCR<br/>(อาจอยู่นอกประเทศ ⚠️)"]

    USER --> LINEP
    USER --> CDN
    STAFF --> CDN
    CDN --> LB --> API
    LINEP -- "Webhook" --> LB
    API --> PG
    WK --> PG
    API --> OBJ
    WK --> OBJ
    API --> SEC
    WK --> SEC
    WK -- "HTTPS ผ่าน NAT" --> LLM
    WK -- "Push" --> LINEP
    PG --> BAK
    API --> MON
    WK --> MON
```

## 2. ชุดเทคโนโลยีที่เสนอ (Technology Stack) ⚠️

ทุกข้อในตารางนี้เป็นข้อเสนอ เลือกได้ใหม่ตามความถนัดของทีม ยกเว้น PostgreSQL ที่ Pat เสนอแล้ว ✅

| ชั้น | ตัวเลือกที่เสนอ | ทางเลือกอื่น | เหตุผล |
|---|---|---|---|
| หน้าบ้าน LIFF | React + Vite (PWA), LIFF SDK | Next.js, Vue | LIFF SDK รองรับ JavaScript โดยตรง · PWA เก็บรูปเมื่อเน็ตหลุด |
| หลังบ้าน (API + Worker) | TypeScript (Node.js) + NestJS หรือ Fastify | Python + FastAPI | ภาษาเดียวกับหน้าบ้าน · ถ้าทีมถนัด Python และงาน AI หนัก ให้เลือก FastAPI |
| ฐานข้อมูล | **PostgreSQL 16+** ✅ + pgvector + PostGIS + pg_trgm | – | หลัก AP8: ฐานข้อมูลตัวเดียวทำได้ทั้งธุรกรรม เวกเตอร์ และแผนที่ |
| ตัดคำไทยสำหรับค้นแบบคำ | ตัดคำในแอป (เช่น PyThaiNLP หรือ ICU) แล้วเก็บลง `tsvector` | ส่วนขยายตัดคำไทยใน PostgreSQL | ⚠️ PostgreSQL ไม่มีตัวตัดคำไทยในตัว ต้องทดสอบ |
| คิวงาน | ตารางคิวใน PostgreSQL (เช่น pg-boss / graphile-worker) | SQS, Cloud Tasks, Redis | ไม่ต้องเพิ่มบริการ · เปลี่ยนเป็นคิวของคลาวด์ได้เมื่อโต |
| สร้าง PDF | HTML → PDF (Headless Chromium) พร้อมฟอนต์ไทย (Sarabun) | ไลบรารี PDF ตรง | จัดหน้าภาษาไทยได้ถูกต้อง |
| AI | LLM ผ่าน API ที่รองรับ Citations + Embedding ที่รองรับภาษาไทย | โมเดลโอเพนซอร์สติดตั้งเอง | เริ่มจาก API เพื่อความเร็ว ✅ ตาม guardrails · ⚠️ ตรวจเงื่อนไขที่ตั้งข้อมูลและการไม่นำไปฝึก |
| สร้างโครงสร้างด้วยโค้ด (IaC) | Terraform / OpenTofu | Pulumi, CDK | ไม่ผูกกับผู้ให้บริการรายเดียว |
| CI/CD | GitHub Actions ✅ (repo อยู่บน GitHub) | – | ทดสอบ → สร้างอิมเมจ → ติดตั้ง staging → อนุมัติ → prod |
| เฝ้าระวัง (Observability) | OpenTelemetry + บริการ log/metrics ของคลาวด์ · Sentry สำหรับหน้าบ้าน | Grafana Cloud | ติดตามค่า LLM และอัตราปฏิเสธของตัวตรวจด้วย |

## 3. เลือกคลาวด์ (Cloud Provider Options) ⚠️

| ตัวเลือก | ข้อดี | ข้อควรตรวจ |
|---|---|---|
| AWS ภูมิภาคกรุงเทพฯ (ap-southeast-7) | บริการครบ (RDS PostgreSQL, ECS Fargate, S3) | ⚠️ ตรวจว่าบริการที่ต้องใช้ทุกตัวเปิดในภูมิภาคนี้แล้ว |
| Google Cloud ภูมิภาคกรุงเทพฯ | Cloud Run + Cloud SQL ใช้ง่ายมากสำหรับทีมเล็ก | ⚠️ ตรวจสถานะการเปิดภูมิภาคและบริการที่มี |
| คลาวด์ภาครัฐ (GDCC) หรือผู้ให้บริการไทย | ตรงเงื่อนไขงานรัฐ | ⚠️ ถ้า DIPROM เป็นผู้จ่าย อาจถูกกำหนดให้ใช้ ต้องถาม |

**ข้อเสนอ:** เขียนแอปให้เป็นคอนเทนเนอร์มาตรฐาน + PostgreSQL มาตรฐาน เพื่อย้ายคลาวด์ได้ แล้วตัดสินผู้ให้บริการหลังรู้ว่าใครจ่ายเงิน (คำถามข้อ 1 ใน [README](README.md))

## 4. ความปลอดภัย (Security Architecture)

```mermaid
flowchart LR
    A["ผู้ใช้"] -- "LINE Login<br/>ID Token" --> B["API ตรวจ Token"]
    B --> C["หา membership<br/>role + tenant"]
    C --> D["SET app.tenant_id<br/>ใน transaction"]
    D --> E[("PostgreSQL RLS<br/>เห็นแค่ข้อมูลของกลุ่ม")]
    F["เจ้าหน้าที่"] -- "LINE Login หรือ Google/อีเมล + MFA ⚠️" --> B
```

| ด้าน | มาตรการ |
|---|---|
| ยืนยันตัวตน | LINE Login สำหรับผู้ใช้ ✅ · เจ้าหน้าที่และผู้ดูแลเนื้อหาต้องเปิด MFA ⚠️ |
| สิทธิ์ | ตามบทบาทใน `membership` + RLS ในฐานข้อมูล (สองชั้น) · ผู้ช่วยมีวันหมดอายุ |
| เครือข่าย | ฐานข้อมูลอยู่ใน subnet ส่วนตัว ไม่มี IP สาธารณะ · WAF หน้า Load Balancer · ตรวจลายเซ็น Webhook ของ LINE |
| เข้ารหัส | TLS 1.2+ ทุกการเชื่อมต่อ · เข้ารหัสดิสก์และ Object Storage ด้วย KMS · ไฟล์แนบเข้าถึงผ่านลิงก์ที่หมดอายุ (Signed URL) |
| ความลับ | เก็บคีย์ LINE, LLM, ฐานข้อมูล ใน Secrets Manager ไม่อยู่ในโค้ด |
| PDPA | บันทึกความยินยอม (`consent`) · ส่งออกและลบข้อมูลตามคำขอ · ไม่ส่งพิกัดแปลงหรือเอกสารสิทธิ์ให้ LLM · ทำบันทึกกิจกรรมการประมวลผล (RoPA) ⚠️ |
| ตรวจสอบย้อนหลัง | `ai_audit_log` + log การเข้าถึงข้อมูลของเจ้าหน้าที่ |

## 5. สภาพแวดล้อมและการติดตั้ง (Environments & Delivery)

```mermaid
flowchart LR
    DEV["นักพัฒนา<br/>docker compose<br/>PostgreSQL ในเครื่อง"] -- "Pull Request" --> CI["GitHub Actions<br/>ทดสอบ + ชุดทดสอบ AI (US-16)"]
    CI -- "merge main" --> STG["staging<br/>ข้อมูลสมมติ"]
    STG -- "อนุมัติ" --> PROD["prod<br/>ภูมิภาคกรุงเทพฯ"]
    CI -. "ย้ายโครงสร้างฐานข้อมูล<br/>(Migration)" .-> STG
```

- **ชุดทดสอบ AI** (ชุดคำถามพร้อมคำตอบที่ถูก) รันใน CI ทุกครั้งที่เปลี่ยน prompt หรือโมเดล ถ้าความถูกต้องของที่มาต่ำกว่าเกณฑ์ให้หยุดการติดตั้ง ✅ ([#19](https://github.com/narapat/DIPROM-AIP/issues/19))
- staging ใช้ข้อมูลสมมติเท่านั้น ห้ามคัดลอกข้อมูลจริงจาก prod ⚠️

## 6. ความต่อเนื่องและการสำรองข้อมูล (Resilience & Backup) ⚠️

| เรื่อง | เป้าหมาย |
|---|---|
| ข้อมูลหายได้มากสุด (RPO) | ≤ 5 นาที (PITR ของ PostgreSQL แบบจัดการ) |
| เวลากู้ระบบ (RTO) | ≤ 4 ชั่วโมง |
| ฐานข้อมูล | Primary + Standby คนละโซน (เปิดเมื่อเริ่มมีผู้ใช้จริง ช่วง dev ใช้ตัวเดียวได้) |
| Object Storage | เปิด Versioning กันลบผิด |
| ซ้อมกู้ข้อมูล | ทุกไตรมาส |

## 7. ค่าใช้จ่ายโดยประมาณช่วง MVP (Rough Cost) ⚠️

ตัวเลขเป็นการประเมินคร่าว ๆ ยังไม่ได้ตรวจกับราคาปัจจุบันของผู้ให้บริการ ใช้เพื่อเทียบสัดส่วนเท่านั้น สมมติ 300 กลุ่ม แต่ละกลุ่มจด 40 บิลต่อเดือน

| รายการ | ประมาณการต่อเดือน | หมายเหตุ |
|---|---|---|
| PostgreSQL แบบจัดการ (เครื่องเล็ก, Standby) | 2,000–6,000 บาท | ส่วนใหญ่เป็นค่าคงที่ |
| คอนเทนเนอร์ API + Worker | 1,000–3,000 บาท | ขยายตามการใช้ |
| Object Storage + CDN | < 500 บาท | รูปบิลบีบอัดแล้ว |
| LLM + OCR | ขึ้นกับโมเดล ⚠️ (≈ 12,000 บิล + คำแนะนำ ≥ 2 ครั้งต่อเหตุการณ์) | ส่วนที่ผันผวนที่สุด ต้องวัดจริงใน `ai_audit_log.cost_usd` |
| LINE OA (ข้อความ Push) | ขึ้นกับแพ็กเกจ ⚠️ | ส่งเฉพาะเตือนสำคัญ |

## 8. คำถามที่ต้องตัดสินใจ (Open Questions)

1. คลาวด์ไหน (ขึ้นกับว่าใครจ่าย และมีข้อกำหนดภาครัฐหรือไม่)
2. ยอมให้ส่งข้อมูล (ที่ไม่ใช่ข้อมูลอ่อนไหว) ไปยัง LLM ที่ประมวลผลนอกประเทศได้หรือไม่ ถ้าไม่ได้ ต้องหาโมเดลที่ให้บริการในประเทศ
3. ทีมพัฒนาถนัด TypeScript หรือ Python
