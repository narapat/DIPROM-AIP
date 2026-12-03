# สถาปัตยกรรมแอปพลิเคชัน (Application Architecture) · TOGAF ระยะ C

_ฉบับร่างแรก 2 ธ.ค. 2569 · เพิ่มโมดูลสื่อ (media) และโหมดห้องอบรม 3 ธ.ค. 2569 · กลับไป [สารบัญ](README.md)_

**สัญลักษณ์:** ✅ = มีที่มาจากเอกสารในโครงการ · ⚠️ = สมมติฐานหรือข้อเสนอ

## สรุปสั้น (TL;DR)

- เสนอ **แอปเดียวแบ่งโมดูลชัด (Modular Monolith)** ⚠️ 1 บริการ API + 1 บริการงานเบื้องหลัง (Worker) ใช้ฐานข้อมูล PostgreSQL ร่วมกัน เหมาะกับทีมเล็กและยังแยกเป็นบริการย่อยได้ภายหลัง
- หน้าบ้าน (Frontend) มี 3 ส่วน: **LINE LIFF สำหรับผู้ใช้** · **LINE OA สำหรับแจ้งเตือนและรับรูป/เสียง** · **เว็บหลังบ้านสำหรับเจ้าหน้าที่และผู้ดูแลเนื้อหา**
- **ชั้น AI แยกเป็นโมดูลของตัวเอง** และเรียกตัวเลขจากเครื่องคำนวณผ่านเครื่องมือ (Tool Call) เท่านั้น ✅ (กฎ G3) งาน AI ส่วนใหญ่ทำล่วงหน้าในงานเบื้องหลังหลังจดบิล ไม่ทำสดตอนเปิดหน้า ✅ (ข้อเสนอเรื่องค่าใช้จ่ายใน guardrails)
- **โมดูลสื่อ (media, M10)** อยู่ในแอปเดิม วาดภาพจากแม่แบบด้วยเครื่องสร้าง PDF ตัวเดิม (HTML → PNG) และประกอบวิดีโอใน Worker ✅ (Pat 3 ธ.ค. 2569) ดู [media-studio.md](../media-studio.md)
- **โหมดห้องอบรม** วิทยากรเปลี่ยนขั้นแล้วหน้าจอทุกกลุ่มเปลี่ยนตาม ใช้การดึงสถานะเป็นระยะ (Polling) ทุก 3–5 วินาที ⚠️ ไม่ต้องเพิ่มบริการ WebSocket [#46](https://github.com/narapat/DIPROM-AIP/issues/46)

---

## 1. ภาพรวมระบบ (System Context · C4 ระดับ 1)

```mermaid
flowchart TB
    OWNER["👩‍🌾 เจ้าของกลุ่ม / สมาชิก / ผู้ช่วย"]
    ADV["🧑‍💼 เจ้าหน้าที่ DIPROM<br/>อ่านอย่างเดียว"]
    CUR["📚 ผู้ดูแลเนื้อหา"]
    SYS["DIPROM-AIP SaaS"]
    LINE["LINE Platform<br/>LIFF, Messaging API, LINE Login"]
    LLM["ผู้ให้บริการ LLM<br/>(รองรับ Citations)"]
    IMG["บริการแก้/สร้างภาพ + TTS ไทย<br/>(ระยะ 2 ⚠️)"]
    OCR["บริการอ่านภาพ/เสียง<br/>OCR, Speech-to-Text ภาษาไทย"]
    GOV["แหล่งข้อมูลรัฐ<br/>อบก., ประกาศแหล่งทุน, แผนที่ป่าไม้ ⚠️"]
    EU["ผู้ซื้อ / ระบบ EU TRACES ⚠️"]

    OWNER --> LINE --> SYS
    ADV --> SYS
    CUR --> SYS
    SYS --> LLM
    SYS --> OCR
    SYS -.-> IMG
    CUR -. "ดาวน์โหลดเอกสารเข้าคลัง" .-> GOV
    SYS -. "ไฟล์ GeoJSON (ผ่านผู้ใช้)" .-> EU
```

## 2. ส่วนประกอบของระบบ (Containers · C4 ระดับ 2)

```mermaid
flowchart LR
    subgraph CLIENT["ฝั่งผู้ใช้"]
        LIFF["LINE LIFF Web App<br/>PWA, ภาษาไทย, ตัวอักษรใหญ่"]
        OA["LINE OA Chat<br/>รับรูป/เสียง แจ้งเตือน"]
        BO["เว็บหลังบ้าน<br/>เจ้าหน้าที่ + ผู้ดูแลเนื้อหา"]
    end
    subgraph APP["แอปพลิเคชัน (Modular Monolith)"]
        API["API Service<br/>REST/JSON"]
        WH["LINE Webhook Handler"]
        WK["Worker<br/>งานเบื้องหลังและงานตั้งเวลา"]
    end
    subgraph DATA["ข้อมูล"]
        PG[("PostgreSQL<br/>+ RLS, pgvector, PostGIS")]
        OBJ[("Object Storage<br/>รูปบิล, เสียง, PDF, สำเนาแหล่งอ้างอิง")]
        Q[["คิวงาน<br/>(ตาราง PostgreSQL ⚠️)"]]
    end
    LIFF --> API
    OA --> WH --> Q
    BO --> API
    API --> PG
    API --> OBJ
    API --> Q
    Q --> WK
    WK --> PG
    WK --> OBJ
    WK --> EXT["LLM / OCR / LINE Push"]
```

| ส่วนประกอบ | หน้าที่ | หมายเหตุ |
|---|---|---|
| **LINE LIFF Web App** | หน้าจอหลักของป้าสมใจ 3 ปุ่มใหญ่ ✅ · ทำงานแบบ PWA เก็บรูปในเครื่องเมื่อเน็ตหลุด ⚠️ | ล็อกอินด้วย LINE Login ไม่ต้องตั้งรหัสผ่าน ✅ |
| **LINE OA Chat** | ส่งรูปบิลหรือเสียงเข้าแชตได้เลย · แจ้งเตือนแผน 30 วัน · ส่งสรุปเข้ากลุ่ม | [#6](https://github.com/narapat/DIPROM-AIP/issues/6), [#10](https://github.com/narapat/DIPROM-AIP/issues/10), [#20](https://github.com/narapat/DIPROM-AIP/issues/20) |
| **เว็บหลังบ้าน** | ผู้ดูแลเนื้อหาจัดการคลัง · เจ้าหน้าที่ DIPROM ดูกลุ่มที่ยินยอมแบบอ่านอย่างเดียว ดูรายงานรวม และดาวน์โหลดรายงานผลงานจากการอบรมเป็น PDF · ผู้ดูแลระบบดูคุณภาพ AI | [#18](https://github.com/narapat/DIPROM-AIP/issues/18), [#19](https://github.com/narapat/DIPROM-AIP/issues/19), [#24](https://github.com/narapat/DIPROM-AIP/issues/24) |
| **API Service** | ตรวจสิทธิ์ ตั้ง `app.tenant_id` ให้ RLS · CRUD ทุกโมดูล | ไม่เรียก LLM ระหว่างคำขอ ยกเว้นคำถามสด |
| **LINE Webhook Handler** | รับเหตุการณ์จาก LINE ตรวจลายเซ็น แล้วใส่คิว | ตอบ LINE ภายในเวลาที่กำหนด |
| **Worker** | อ่านบิล · คำนวณต้นทุน/คาร์บอน · สร้างและตรวจคำแนะนำ · สร้าง PDF · สร้างภาพจากแม่แบบและประกอบวิดีโอสไลด์ · ตรวจวันหมดอายุแหล่งอ้างอิง · ส่งแจ้งเตือน | งานทำซ้ำได้อย่างปลอดภัย (Idempotent) |

## 3. โมดูลภายในแอป (Components · C4 ระดับ 3)

แต่ละโมดูลเป็นเจ้าของตารางของตัวเอง เรียกกันผ่านอินเทอร์เฟซภายใน ไม่อ่านตารางของโมดูลอื่นตรง ⚠️ เพื่อแยกออกเป็นบริการภายหลังได้

**จุดขยาย:** โมดูลที่ผูกกับใบงานสินค้า (cost, ส่วนบรรจุภัณฑ์ของ carbon-esg) ถือเป็น "ชุดใบงานสินค้า" (Product Worksheet Pack) ส่วน records, finance, funding, plan30, reporting และชั้น AI เป็นแกนกลาง ในอนาคตชุดใบงานบริการจะเสียบเข้าแกนกลางเดียวกันได้ ✅ (Pat ตัดสิน MVP แรก = สินค้า) ยังไม่ออกแบบชุดบริการ ดู [README หัวข้อ 5](README.md#5-จุดขยายในอนาคต-extension-points)

```mermaid
flowchart TB
    subgraph CORE["แกนกลาง"]
        IAM["identity<br/>ผู้เช่า ผู้ใช้ สิทธิ์ ความยินยอม"]
        REC["records (M1)<br/>บิล รายการ ไฟล์แนบ"]
        CALC["calc-engine<br/>สูตรต้นทุน คาร์บอน การเงิน<br/>(ไม่มี AI)"]
    end
    subgraph BIZ["โมดูลธุรกิจ"]
        PROF["profile (M0)"]
        COST["cost (M3)"]
        CARB["carbon-esg (M4)"]
        FIN["finance (M5)"]
        DIAG["diagnose (M2)"]
        FUND["funding (M6)"]
        EUDR["eudr (M7)"]
        PLAN["plan30 (M8)"]
        MEDIA["media (M10)<br/>แม่แบบ ชุดแบรนด์ วิดีโอ"]
    end
    subgraph AI["ชั้น AI ที่อ้างที่มา"]
        REG["source-registry"]
        RET["retriever<br/>ค้นคำ + ความหมาย"]
        GEN["generator"]
        VER["verifier<br/>ตัวตรวจที่มา"]
        CARD["suggestion-service<br/>การ์ด + decision log"]
    end
    subgraph SUP["บริการเสริม"]
        EXTR["extraction<br/>OCR / เสียง"]
        DOC["document<br/>สร้าง PDF / PNG / GeoJSON"]
        NOTI["notification<br/>LINE push"]
    end

    REC --> EXTR
    REC --> CALC
    COST --> CALC
    CARB --> CALC
    FIN --> CALC
    PROF --> IAM
    BIZ --> CARD
    CARD --> RET --> REG
    CARD --> GEN
    GEN -- "Tool Call" --> CALC
    GEN --> VER
    FUND --> DOC
    EUDR --> DOC
    PLAN --> NOTI
    MEDIA --> CALC
    MEDIA --> DOC
    MEDIA --> NOTI
    FIN --> NOTI
```

| โมดูล | ตารางหลัก (ดู [02](02-data-architecture.md)) | Issue |
|---|---|---|
| identity | tenant, app_user, membership, consent, subscription, access_log | [#4](https://github.com/narapat/DIPROM-AIP/issues/4), [#21](https://github.com/narapat/DIPROM-AIP/issues/21) |
| records | record, record_item, attachment, extraction_field, counterparty, stock_item, stock_count, receivable | [#5](https://github.com/narapat/DIPROM-AIP/issues/5), [#6](https://github.com/narapat/DIPROM-AIP/issues/6), [#26](https://github.com/narapat/DIPROM-AIP/issues/26) |
| calc-engine | cost_snapshot, carbon_result, emission_factor, supplier_quote, sales_channel, promo_bundle, scenario | [#7](https://github.com/narapat/DIPROM-AIP/issues/7), [#8](https://github.com/narapat/DIPROM-AIP/issues/8), [#25](https://github.com/narapat/DIPROM-AIP/issues/25) |
| carbon-esg | esg_criterion, esg_evidence | [#8](https://github.com/narapat/DIPROM-AIP/issues/8), [#9](https://github.com/narapat/DIPROM-AIP/issues/9) |
| finance | liability, finance_setting, tax_check (+ อ่าน record_item, receivable ผ่าน calc-engine) | [#10](https://github.com/narapat/DIPROM-AIP/issues/10), [#26](https://github.com/narapat/DIPROM-AIP/issues/26), [#28](https://github.com/narapat/DIPROM-AIP/issues/28) |
| diagnose | worksheet_submission (ฝึก 1) + decision ⚠️ (ยังไม่ได้ออกแบบละเอียด) | [#11](https://github.com/narapat/DIPROM-AIP/issues/11) |
| funding | business_plan, plan_section, funding_program, export_file | [#12](https://github.com/narapat/DIPROM-AIP/issues/12), [#13](https://github.com/narapat/DIPROM-AIP/issues/13) |
| eudr | plot, raw_lot, lot_source | [#14](https://github.com/narapat/DIPROM-AIP/issues/14), [#15](https://github.com/narapat/DIPROM-AIP/issues/15) |
| plan30 | action_plan, action_task, decision_criterion | [#20](https://github.com/narapat/DIPROM-AIP/issues/20) |
| worksheet | worksheet_template, worksheet_submission, survey_tally (นำเข้าใบงานจากรูปถ่าย/ไฟล์ ทั้ง 15 แผ่น) | [#29](https://github.com/narapat/DIPROM-AIP/issues/29), [#27](https://github.com/narapat/DIPROM-AIP/issues/27) |
| ชั้น AI | source*, suggestion, citation, decision, ai_audit_log | [#16](https://github.com/narapat/DIPROM-AIP/issues/16)–[#19](https://github.com/narapat/DIPROM-AIP/issues/19) |
| reporting | มุมมอง advisor_tenant_summary, program_aggregate (อ่านอย่างเดียว) + สร้าง PDF รายงานผลงานผ่านโมดูล document | [#24](https://github.com/narapat/DIPROM-AIP/issues/24) |
| content | worksheet_submission (ฝึก 6, 7, ภาคค่ำ 2) · ตัวตรวจคำต้องห้าม (P1) · ไอเดียจากของเหลือ (ระยะ 2) | [#22](https://github.com/narapat/DIPROM-AIP/issues/22), [#23](https://github.com/narapat/DIPROM-AIP/issues/23) |
| media (M10) | brand_kit, media_template, media_asset, media_job, media_quota_usage · อ่านราคาและชุดโปรโมชันจาก calc-engine · ทุกข้อความผ่านตัวตรวจคำต้องห้ามของ content ก่อนวาด | [#41](https://github.com/narapat/DIPROM-AIP/issues/41)–[#45](https://github.com/narapat/DIPROM-AIP/issues/45) |
| cohort | โหมดห้องอบรม: ขั้นปัจจุบันของรุ่น (`program.current_step` ⚠️) · กระดานความคืบหน้า · QR เชิญ | [#30](https://github.com/narapat/DIPROM-AIP/issues/30), [#31](https://github.com/narapat/DIPROM-AIP/issues/31), [#46](https://github.com/narapat/DIPROM-AIP/issues/46), [#47](https://github.com/narapat/DIPROM-AIP/issues/47) |

---

## 4. การทำงานของชั้น AI ที่อ้างที่มา (Grounded AI Flow)

ทำตามขั้น ①–⑥ ใน [ai-suggestion-guardrails.md](../ai-suggestion-guardrails.md) ✅ แผนภาพนี้แสดงว่าแต่ละขั้นอยู่ในส่วนประกอบไหน

```mermaid
sequenceDiagram
    participant W as Worker
    participant S as suggestion-service
    participant R as retriever
    participant C as calc-engine
    participant G as generator (LLM)
    participant V as verifier
    participant DB as PostgreSQL
    W->>S: เหตุการณ์ "บิลยืนยันแล้ว" (tenant, โมดูล)
    S->>S: ① จัดประเภท / ตรวจนอกขอบเขต (G9)
    S->>R: ② ดึงข้อมูลกลุ่ม + ค้นคลัง
    R->>DB: tsvector + pgvector (เฉพาะ source ที่ active และยังไม่หมดอายุ)
    R-->>S: ท่อนข้อความ + คะแนนความเกี่ยวข้อง
    alt ต่ำกว่าเกณฑ์ (G5)
        S->>DB: บันทึกการ์ด "ยังไม่มีข้อมูลยืนยัน"
    else ผ่านเกณฑ์
        S->>G: ③ สร้างคำแนะนำด้วยแม่แบบบังคับที่มา
        G->>C: Tool Call: ต้นทุน / คาร์บอน / what-if
        C-->>G: ตัวเลข + รหัสผลคำนวณ
        G-->>S: ประโยค + รหัสที่มา
        S->>V: ④ ตรวจ (entailment, ตัวเลขตรง, ไม่หมดอายุ, คำต้องห้าม)
        V-->>S: ผลต่อประโยค
        S->>DB: ⑤ suggestion + citation (≤3 ทางเลือก) · ⑥ ai_audit_log
    end
```

## 5. การเชื่อมต่อภายนอก (Integrations)

| ระบบภายนอก | ใช้ทำอะไร | วิธีเชื่อม | สถานะ |
|---|---|---|---|
| LINE Login / LIFF | ยืนยันตัวตน เปิดแอปใน LINE | OAuth/OIDC ของ LINE | ✅ จำเป็นสำหรับ MVP |
| LINE Messaging API | รับรูป/เสียงจากแชต แจ้งเตือน ส่งสรุป | Webhook + Push | ✅ MVP · ⚠️ ค่าส่งข้อความตามแพ็กเกจ LINE OA ต้องคำนวณ |
| ผู้ให้บริการ LLM | สร้างและตรวจคำแนะนำ อ่านบิล | HTTPS API | ⚠️ เลือกโมเดลที่รองรับ Citations และภาษาไทยดี |
| OCR / Speech-to-Text ภาษาไทย | อ่านบิล ฟังเสียง | API หรือใช้ LLM แบบดูภาพได้ | ⚠️ ต้องทดสอบความแม่นกับบิลไทยจริง |
| ตาราง EF ของ อบก. | ค่าการปล่อยก๊าซ | ผู้ดูแลนำเข้าด้วยมือ (ไม่ดึงอัตโนมัติ) | ✅ ตามกติกาคลัง |
| ประกาศแหล่งทุน | รายการทุนและวันปิดรับ | ผู้ดูแลนำเข้า | ✅ ตามกติกาคลัง |
| แผนที่ป่าไม้ | ตรวจแปลงทับป่า (EUDR) | ชั้นข้อมูลแผนที่นำเข้า PostGIS | ⚠️ ระยะ 2 ต้องหาชุดข้อมูล |
| Farmbook / ทะเบียนเกษตรกร | เชื่อมเลขทะเบียน | API | ⚠️ ยังไม่รู้ว่ามี API ให้ใช้ |
| บริการแก้/สร้างภาพ (Image Edit / Generation) | ตกแต่งพื้นหลังรูปจริง โลโก้ ภาพประกอบ (ระดับ 2–3) | HTTPS API ผ่าน Worker | ⚠️ ระยะ 2 · เลือกเจ้าที่ทำ Inpainting ด้วย Mask ได้ และไม่นำภาพไปฝึกโมเดล |
| Text-to-Speech ภาษาไทย | เสียงพูดในวิดีโอสไลด์ (ระดับ 4) | HTTPS API | ⚠️ ระยะ 2 ต้องทดสอบความเป็นธรรมชาติของเสียงไทย |
| EU TRACES | ระบบรับ Due Diligence Statement | ไม่เชื่อมตรง ส่งไฟล์ GeoJSON ให้ผู้ซื้อ | ✅ ตามการออกแบบ EUDR |

## 6. ข้อกำหนดที่ไม่ใช่ฟังก์ชัน (Non-functional Requirements) ⚠️

| ด้าน | เป้าหมายเบื้องต้น | เหตุผล |
|---|---|---|
| ความเร็วหน้าจอ | เปิดหน้าแรกใน LIFF < 3 วินาทีบน 4G ต่างจังหวัด | ผู้ใช้สูงวัย ไม่รอ |
| เวลาอ่านบิล | แสดงผลให้ยืนยัน < 10 วินาที | ป้าต้องยืนยันทันที |
| การ์ดคำแนะนำ | พร้อมแสดงก่อนผู้ใช้เปิดหน้า (สร้างล่วงหน้า) | ประหยัดค่า LLM + เร็ว |
| ความพร้อมใช้งาน (Availability) | 99.5% ต่อเดือน | ไม่ใช่ระบบวิกฤต แต่ต้องใช้ได้ช่วงอบรม |
| ความถูกต้องของที่มา | ≥ 98% (ตามตัวชี้วัดใน guardrails ✅) | หลัก AP3 |
| การเข้าถึง (Accessibility) | ตัวอักษร ≥ 18pt ✅ ปุ่มใหญ่ อ่านออกเสียงได้ | ผู้ใช้วัย 45+ |
| จอเล็ก (Mobile-first) | ใช้ได้ครบที่จอกว้าง 360 px ไม่มีเลื่อนแนวนอน ไม่มีฟีเจอร์ที่ต้องใช้คอมพิวเตอร์ ✅ | Pat เห็นในห้องอบรมว่าผู้เข้าอบรมใช้มือถือจอเล็กเป็นหลัก [#48](https://github.com/narapat/DIPROM-AIP/issues/48) |
| สร้างภาพจากแม่แบบ | < 5 วินาที ⚠️ | กดปุ่มเดียวได้ภาพ [#41](https://github.com/narapat/DIPROM-AIP/issues/41) |
| วิดีโอสไลด์ | เสร็จภายใน 2 นาที แจ้งใน LINE ไฟล์ ≤ 20 MB ⚠️ | ส่งต่อใน LINE ได้ [#45](https://github.com/narapat/DIPROM-AIP/issues/45) |
| โหมดห้องอบรม | หน้าจอผู้เข้าอบรมเปลี่ยนตามวิทยากรภายใน 5 วินาที รองรับ 50 กลุ่มพร้อมกัน ⚠️ | [#46](https://github.com/narapat/DIPROM-AIP/issues/46) |
| ขยายได้ | 10,000 กลุ่ม บนเครื่องฐานข้อมูลตัวเดียว | ขนาดผู้เข้าอบรม DIPROM ต่อปี ⚠️ ต้องถามตัวเลขจริง |
