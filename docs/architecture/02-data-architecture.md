# สถาปัตยกรรมข้อมูล (Data Architecture) · TOGAF ระยะ C

_ฉบับร่างแรก 2 ธ.ค. 2569 · กลับไป [สารบัญ](README.md) · ฐานข้อมูลหลัก PostgreSQL ✅ (Pat เสนอ)_

**สัญลักษณ์:** ✅ = มีที่มาจากเอกสารในโครงการ · ⚠️ = สมมติฐานหรือข้อเสนอ

## สรุปสั้น (TL;DR)

- ใช้ **PostgreSQL ตัวเดียว** เก็บทั้งข้อมูลธุรกรรม คลังแหล่งอ้างอิง (พร้อมเวกเตอร์ผ่าน pgvector) และบันทึกตรวจสอบ ⚠️ ส่วนรูปบิลและไฟล์ PDF เก็บในที่เก็บวัตถุ (Object Storage) แล้วเก็บแค่ลิงก์และค่าแฮชในฐานข้อมูล
- ข้อมูลแบ่งเป็น **6 โดเมน** ตามความสามารถทางธุรกิจใน [01](01-business-architecture.md) โดยมี **รายการบันทึก (`record_item`) เป็นแกน** ทุกตัวเลขต้นทุน คาร์บอน และ ESG คำนวณจากตารางนี้ ✅ (หลัก AP2)
- แยกผู้เช่าด้วย **คอลัมน์ `tenant_id` + Row-Level Security (RLS)** ⚠️ และแยก "ข้อมูลกลาง" (คลังแหล่งอ้างอิง ค่าการปล่อยก๊าซ) ที่ทุกผู้เช่าอ่านร่วมกันได้ แต่แก้ได้เฉพาะผู้ดูแลเนื้อหา
- **ข้อมูลตามใบงาน** (คู่ค้า สต็อก ลูกหนี้ ช่องทางขาย ชุดโปรโมชัน หนี้สิน เกณฑ์ตัดสินใจ และการส่งใบงานแต่ละแผ่น) อยู่ในหัวข้อ 2.6 ✅ เพิ่มหลังตรวจใบงานจริง
- **สื่อที่ระบบสร้าง** (ภาพจากแม่แบบ ภาพตกแต่ง โลโก้ วิดีโอสไลด์) อยู่ในหัวข้อ 2.7 ✅ เพิ่ม 3 ธ.ค. 2569 เก็บไฟล์ใน Object Storage และจำว่าภาพแต่ละชิ้นสร้างจากข้อมูลชุดไหน
- ทุกค่าที่อ้างอิงภายนอก (เช่น Emission Factor) **เก็บแบบมีฉบับ (Versioned)** ผลคำนวณจึงย้อนได้ว่าใช้ฉบับไหน ✅ (กฎ G4)

---

## 1. โดเมนข้อมูล (Data Domains)

```mermaid
flowchart LR
    subgraph T["ข้อมูลของผู้เช่า (แยกด้วย tenant_id + RLS)"]
        D1["① ตัวตนและสิทธิ์<br/>tenant, user, membership"]
        D2["② ธุรกรรม<br/>record, record_item, attachment"]
        D3["③ การผลิตและต้นทุน<br/>product, production_batch, cost_snapshot"]
        D4["④ ความยั่งยืน<br/>carbon_result, esg_evidence, plot, lot"]
        D5["⑤ แผนและเอกสาร<br/>business_plan, action_plan, export,<br/>media_asset"]
        D6T["⑥ก AI ของผู้เช่า<br/>suggestion, citation, decision"]
    end
    subgraph G["ข้อมูลกลาง (อ่านร่วม แก้โดยผู้ดูแล)"]
        D6G["⑥ข คลังแหล่งอ้างอิง<br/>source, source_version, source_chunk"]
        REF["ข้อมูลอ้างอิง<br/>emission_factor, funding_program, unit"]
    end
    D2 --> D3 --> D4 --> D5
    D2 --> D4
    D6G --> D6T
    REF --> D3
    REF --> D4
    D6T --> D5
```

| โดเมน | เจ้าของข้อมูล (Data Owner) | ความลับ | ตัวอย่างข้อมูลส่วนบุคคล (PDPA) |
|---|---|---|---|
| ① ตัวตนและสิทธิ์ | เจ้าของกลุ่ม | ลับ | ชื่อ LINE user id เบอร์โทร |
| ② ธุรกรรม | เจ้าของกลุ่ม | ลับ | รูปบิลอาจมีชื่อ/ที่อยู่ |
| ③ การผลิตและต้นทุน | เจ้าของกลุ่ม | ลับทางการค้า | – |
| ④ ความยั่งยืน | เจ้าของกลุ่ม | ลับ / **อ่อนไหว** | พิกัดแปลง เอกสารสิทธิ์ เลขทะเบียนเกษตรกร |
| ⑤ แผนและเอกสาร | เจ้าของกลุ่ม | ลับ | ชื่อสมาชิกในแผน |
| ⑥ก AI ของผู้เช่า | เจ้าของกลุ่ม (ระบบสร้าง) | ลับ | คำถามที่ป้าพิมพ์/พูด |
| ⑥ข คลังและข้อมูลอ้างอิง | ผู้ดูแลเนื้อหา | สาธารณะ/ใช้ภายใน | – |

---

## 2. แบบจำลองข้อมูลเชิงตรรกะ (Logical Data Model)

แบ่ง ERD เป็นส่วน ๆ เพื่อให้อ่านง่าย ทุกตารางของผู้เช่ามี `tenant_id`, `created_at`, `created_by`, `updated_at` (ไม่ได้เขียนซ้ำในแผนภาพ)

### 2.1 ตัวตน สิทธิ์ และการสมัครใช้ (Identity, Access, Subscription)

```mermaid
erDiagram
    PROGRAM ||--o{ TENANT : "รุ่นอบรมที่มา"
    TENANT ||--o{ MEMBERSHIP : has
    APP_USER ||--o{ MEMBERSHIP : has
    TENANT ||--o{ SUBSCRIPTION : "สมัครใช้"
    ORGANIZATION ||--o{ PROGRAM : "จัดอบรม"
    ORGANIZATION ||--o{ SUBSCRIPTION : "จ่ายแทนได้"
    TENANT ||--o{ CONSENT : "ความยินยอม PDPA"
    APP_USER ||--o{ CONSENT : gives

    TENANT {
        uuid id PK
        text name "ชื่อกลุ่ม เช่น กลุ่มฟักทองอบกรอบ"
        text tenant_type "community_enterprise | processor | farmer"
        text registration_no "เลขทะเบียนวิสาหกิจชุมชน"
        text province
        uuid program_id FK
        jsonb standards "มผช. อย. GMP"
    }
    APP_USER {
        uuid id PK
        text line_user_id UK
        text display_name
        text phone
        text locale "th"
    }
    MEMBERSHIP {
        uuid tenant_id FK
        uuid user_id FK
        text role "owner | member | helper | advisor | trainer (อ่านอย่างเดียว, AD11)"
        timestamptz expires_at "สิทธิ์ผู้ช่วยหมดอายุได้"
    }
    ORGANIZATION {
        uuid id PK
        text name "เช่น ศูนย์ส่งเสริมอุตสาหกรรมภาค ⚠️"
    }
    PROGRAM {
        uuid id PK
        uuid organization_id FK
        text name "หลักสูตรเกษตรอุตสาหกรรม ลพบุรี"
        date start_date
    }
    SUBSCRIPTION {
        uuid id PK
        uuid tenant_id FK
        uuid payer_org_id FK "null = ผู้ใช้จ่ายเอง"
        text plan
        date valid_until
    }
    CONSENT {
        uuid id PK
        uuid tenant_id FK
        uuid user_id FK
        text purpose "plot_location | land_doc | share_advisor"
        text policy_version
        timestamptz granted_at
        timestamptz revoked_at
    }
```

### 2.2 ธุรกรรมและหลักฐาน (Records & Evidence) · แกนของระบบ

```mermaid
erDiagram
    TENANT ||--o{ RECORD : has
    RECORD ||--|{ RECORD_ITEM : contains
    RECORD ||--o{ ATTACHMENT : "รูปบิล/เสียง"
    RECORD_ITEM }o--|| CATEGORY : "หมวด"
    RECORD_ITEM }o--o| UNIT : "หน่วย"
    RECORD_ITEM }o--o| PRODUCTION_BATCH : "ผูกรอบผลิต"
    RECORD_ITEM ||--o{ EXTRACTION_FIELD : "ผลอ่านต่อช่อง"

    RECORD {
        uuid id PK
        uuid tenant_id FK
        text kind "purchase | sale | expense | wage | waste"
        date record_date
        text source "photo | voice | quick_button | manual | worksheet_import"
        text status "draft | needs_confirm | confirmed | void"
        uuid confirmed_by FK
        timestamptz confirmed_at
    }
    RECORD_ITEM {
        uuid id PK
        uuid record_id FK
        text description "แก๊ส 15 กก."
        numeric quantity
        uuid unit_id FK
        numeric amount_thb
        text category_code "lpg | electricity | fuel | packaging | raw_material | labour"
        uuid counterparty_id FK "ผู้ขาย/ลูกค้า"
        uuid batch_id FK
    }
    ATTACHMENT {
        uuid id PK
        uuid record_id FK
        text storage_key "ที่อยู่ใน Object Storage"
        text sha256
        text mime_type
        boolean contains_pii
    }
    EXTRACTION_FIELD {
        uuid id PK
        uuid record_item_id FK
        text field_name
        text raw_value
        numeric confidence
        boolean asked_user "ถามป้าแล้วหรือยัง (ห้ามเดา)"
    }
    CATEGORY {
        text code PK
        text name_th
        boolean is_carbon_activity "ใช้คิดคาร์บอน"
    }
    UNIT {
        uuid id PK
        text code "kg | l | kWh | tank_15kg"
        numeric to_base_factor
    }
```

**กติกาข้อมูล:**
- รายการที่ `status = confirmed` เท่านั้นที่นำไปคำนวณ ✅ (ใบงาน "ห้ามเดา" และ [#5](https://github.com/narapat/DIPROM-AIP/issues/5))
- ห้ามแก้ทับรายการที่ยืนยันแล้ว ให้ยกเลิก (`void`) แล้วสร้างใหม่ เพื่อให้ผลคำนวณเก่ายังย้อนได้ ⚠️

### 2.3 การผลิต ต้นทุน และความยั่งยืน (Production, Cost, Sustainability)

```mermaid
erDiagram
    TENANT ||--o{ PRODUCT : sells
    PRODUCT ||--o{ PRODUCTION_BATCH : "รอบผลิต"
    PRODUCT ||--o{ COST_SNAPSHOT : "ผลคำนวณต้นทุน"
    PRODUCT ||--o{ CARBON_RESULT : "ผลคำนวณคาร์บอน"
    CARBON_RESULT }o--|{ EMISSION_FACTOR : "ใช้ค่า EF ฉบับ"
    TENANT ||--o{ ESG_EVIDENCE : has
    ESG_EVIDENCE }o--|| ESG_CRITERION : "ข้อ E1–G4"
    TENANT ||--o{ PLOT : "แปลงสมาชิก (EUDR)"
    PLOT ||--o{ LOT_SOURCE : ""
    RAW_LOT ||--|{ LOT_SOURCE : "ล็อตมาจากแปลง"
    TENANT ||--o{ RAW_LOT : has

    PRODUCT {
        uuid id PK
        uuid tenant_id FK
        text name "ฟักทองอบกรอบ 50 กรัม"
        numeric selling_price
        numeric floor_price "ขายต่ำสุด ผู้ใช้ตั้งเอง (ฝึก 3)"
        boolean eudr_commodity "มียาง ปาล์ม กาแฟ ไม้ โกโก้"
        text packaging_type
    }
    PRODUCTION_BATCH {
        uuid id PK
        uuid product_id FK
        date batch_date
        integer units_produced
        numeric waste_kg
        text waste_destination "discard | sell | compost | new_product"
    }
    COST_SNAPSHOT {
        uuid id PK
        uuid product_id FK
        text period "2026-11"
        numeric unit_cost
        numeric min_price
        jsonb breakdown "ต้นทุนรายหมวด"
        jsonb input_record_ids "รายการบิลที่ใช้"
        text formula_version
        text completeness "complete | partial"
    }
    CARBON_RESULT {
        uuid id PK
        uuid product_id FK
        text scope "cfo | cfp"
        text period
        numeric kgco2e
        jsonb breakdown
        jsonb input_record_ids
        text formula_version
    }
    EMISSION_FACTOR {
        uuid id PK
        text activity_code "lpg | grid_electricity | diesel"
        numeric value
        text unit "kgCO2e/kg"
        uuid source_version_id FK "ตาราง อบก. ฉบับไหน"
        date valid_from
        date valid_until
    }
    ESG_CRITERION {
        text code PK "E1 ... G4"
        text label_th
    }
    ESG_EVIDENCE {
        uuid id PK
        uuid tenant_id FK
        text criterion_code FK
        text evidence_type "record | attachment | profile_field | calc"
        uuid evidence_ref
        text status "met | partial | missing"
    }
    PLOT {
        uuid id PK
        uuid tenant_id FK
        uuid member_user_id FK
        geography geom "Point หรือ Polygon (PostGIS)"
        numeric gps_accuracy_m
        numeric area_ha
        text land_doc_type "โฉนด | ส.ป.ก."
        uuid land_doc_attachment_id FK
        text forest_check "not_checked | clear | review"
    }
    RAW_LOT {
        uuid id PK
        uuid tenant_id FK
        date received_date
        numeric quantity_kg
    }
    LOT_SOURCE {
        uuid lot_id FK
        uuid plot_id FK
        numeric share_kg
    }
```

**หมายเหตุ:**
- **จุดขยาย (Extension Point):** ใน MVP แรกตาราง `PRODUCT` คือ "สิ่งที่ขาย" (Offering) ที่มี `kind = product` เพียงแบบเดียว ✅ (Pat: MVP แรกเน้นสินค้า) แนะนำให้ตั้งชื่อตารางจริงว่า `offering` พร้อมคอลัมน์ `kind` และ `unit_of_sale` ตั้งแต่แรก เพื่อเพิ่มบริการภายหลังได้โดยไม่ย้ายข้อมูล ยังไม่ออกแบบตารางของบริการ ดู [README หัวข้อ 5](README.md#5-จุดขยายในอนาคต-extension-points)
- `COST_SNAPSHOT` และ `CARBON_RESULT` เป็น **ผลคำนวณที่เก็บไว้ (Materialized Result)** สร้างโดยเครื่องคำนวณ ไม่ใช่ AI ✅ (G3) เก็บรายการบิลที่ใช้และฉบับสูตร ทำให้การ์ดคำแนะนำชี้ "คิดจากบิลแก๊ส 3 ใบ" ได้ ✅
- ข้อมูลแปลงใช้ส่วนขยาย **PostGIS** ⚠️ เพื่อเทียบกับแผนที่ป่าไม้และส่งออก GeoJSON ([#15](https://github.com/narapat/DIPROM-AIP/issues/15))

### 2.4 แผนธุรกิจและแผน 30 วัน (Plans & Exports)

```mermaid
erDiagram
    TENANT ||--o{ BUSINESS_PLAN : has
    BUSINESS_PLAN ||--|{ PLAN_SECTION : "9 ช่อง + ความยั่งยืน"
    PLAN_SECTION }o--o{ SUGGESTION : "ร่างจากคำแนะนำ"
    BUSINESS_PLAN }o--o{ FUNDING_PROGRAM : "แหล่งทุนเป้าหมาย"
    BUSINESS_PLAN ||--o{ EXPORT_FILE : "PDF แต่ละฉบับ"
    TENANT ||--o{ ACTION_PLAN : "แผน 30 วัน"
    ACTION_PLAN ||--|{ ACTION_TASK : has
    ACTION_TASK }o--o| DECISION : "มาจากสิ่งที่ป้าเลือก"

    BUSINESS_PLAN {
        uuid id PK
        uuid tenant_id FK
        text template_code "แม่แบบตามแหล่งทุน"
        text status "draft | ready | exported"
    }
    PLAN_SECTION {
        uuid id PK
        uuid plan_id FK
        text section_code
        text content
        text edited_by_user "true ถ้าป้าแก้เอง"
    }
    FUNDING_PROGRAM {
        uuid id PK
        text name
        text agency "ธ.ก.ส. | SME D Bank | ..."
        uuid source_version_id FK "ประกาศฉบับไหน"
        date application_deadline
        date valid_until "ห้ามเดาดอกเบี้ย ใช้จากประกาศ"
    }
    EXPORT_FILE {
        uuid id PK
        uuid plan_id FK
        text storage_key
        text sha256
        jsonb citations_snapshot "ที่มาทั้งหมด ณ วันส่งออก"
    }
    ACTION_PLAN {
        uuid id PK
        uuid tenant_id FK
        date start_date
    }
    ACTION_TASK {
        uuid id PK
        uuid action_plan_id FK
        text title
        date due_date
        text status
        uuid decision_id FK
    }
```

### 2.5 AI ที่อ้างที่มา และคลังแหล่งอ้างอิง (Grounded AI & Source Registry)

โครงนี้ทำให้กฎ G1–G13 ใน [ai-suggestion-guardrails.md](../ai-suggestion-guardrails.md) บังคับใช้ได้ด้วยข้อมูล ✅

```mermaid
erDiagram
    SOURCE ||--|{ SOURCE_VERSION : "ฉบับ"
    SOURCE_VERSION ||--|{ SOURCE_CHUNK : "ท่อนข้อความ + เวกเตอร์"
    SUGGESTION ||--|{ CITATION : "ทุกประโยคต้องมี"
    CITATION }o--o| SOURCE_CHUNK : "แหล่งอ้างอิง"
    CITATION }o--o| RECORD_ITEM : "ข้อมูลของกลุ่ม"
    CITATION }o--o| COST_SNAPSHOT : "ผลคำนวณ"
    SUGGESTION ||--o{ DECISION : "ป้าเลือก"
    SUGGESTION ||--|| AI_AUDIT_LOG : ""
    TENANT ||--o{ SUGGESTION : has

    SOURCE {
        text id PK "tgo-ef-cfp-2567"
        text title_th
        text agency "อบก."
        text trust_level "official | government_pr | media"
        text curator
        text_list modules
    }
    SOURCE_VERSION {
        uuid id PK
        text source_id FK
        text version_label
        date published_at
        date reviewed_at
        date valid_until "G4"
        text original_url
        text storage_key "สำเนาที่เก็บไว้"
        text sha256
        text status "active | superseded | expired"
    }
    SOURCE_CHUNK {
        uuid id PK
        uuid source_version_id FK
        text content_th
        tsvector tsv "ค้นแบบคำ (ตัดคำไทยก่อน)"
        vector embedding "pgvector"
        text locator "หน้า/ข้อ"
    }
    SUGGESTION {
        uuid id PK
        uuid tenant_id FK
        text module "cost | carbon | funding ..."
        text label "verified | partial | idea | no_source"
        jsonb options "ไม่เกิน 3 ทางเลือก (G7)"
        text trigger "record_confirmed | user_question"
        timestamptz generated_at
        boolean stale "ที่มาหมดอายุ/เปลี่ยนฉบับ"
    }
    CITATION {
        uuid id PK
        uuid suggestion_id FK
        integer sentence_index
        text source_type "user_data | official | calculation"
        uuid ref_id
        text quoted_span
        boolean verified "ผ่านตัวตรวจ"
    }
    DECISION {
        uuid id PK
        uuid suggestion_id FK
        uuid user_id FK
        integer chosen_option
        timestamptz decided_at
    }
    AI_AUDIT_LOG {
        uuid suggestion_id PK
        text model_id
        text prompt_hash
        jsonb retrieved_ids
        jsonb verifier_result
        integer latency_ms
        numeric cost_usd
    }
```

### 2.6 ข้อมูลตามใบงาน: คู่ค้า สต็อก ลูกหนี้ ช่องทาง และใบงาน (Worksheet Data)

_เพิ่ม 2 ธ.ค. 2569 จากการตรวจใบงานจริง 15 แผ่น ✅ ดู [workshop-feature-mapping.md](../workshop-feature-mapping.md)_

ใบงานใช้ข้อมูลหลายอย่างที่ ERD เดิมยังไม่มี เช่น กติกาสต็อก (ฝึก 3) ลูกค้าเครดิต (ฝึก 3, 10, 11) ข้อเสนอผู้ขาย (ฝึก 4) ช่องทางขายที่มีค่าธรรมเนียมและวันได้เงิน (ฝึก 5, ภาคค่ำ, ช่วง 11) ชุดโปรโมชัน หนี้สิน (ฝึก 11) เกณฑ์ตัดสินใจ (ฝึก 8, ช่วง 15) และการลอง "ถ้า..." ทุกแผ่น

```mermaid
erDiagram
    TENANT ||--o{ COUNTERPARTY : "ผู้ขาย/ลูกค้า"
    COUNTERPARTY ||--o{ SUPPLIER_QUOTE : "ข้อเสนอ (ฝึก 4)"
    COUNTERPARTY ||--o{ RECEIVABLE : "ค้างจ่าย"
    RECORD ||--o| RECEIVABLE : "ขายเชื่อ"
    TENANT ||--o{ STOCK_ITEM : "ของที่ต้องดู"
    STOCK_ITEM ||--o{ STOCK_COUNT : "นับได้วันนี้"
    TENANT ||--o{ SALES_CHANNEL : has
    PRODUCT ||--o{ PROMO_BUNDLE : "ชุดโปรโมชัน"
    SALES_CHANNEL ||--o{ PROMO_BUNDLE : "ขายทาง"
    TENANT ||--o{ LIABILITY : "หนี้สิน (ฝึก 11)"
    TENANT ||--o{ FINANCE_SETTING : "เงินสดขั้นต่ำ"
    WORKSHEET_TEMPLATE ||--o{ WORKSHEET_SUBMISSION : "ฉบับใบงาน"
    TENANT ||--o{ WORKSHEET_SUBMISSION : has
    WORKSHEET_SUBMISSION ||--o{ SCENARIO : "ลอง ถ้า..."
    WORKSHEET_SUBMISSION ||--o| DECISION : "ฉันเลือกทำ 1 อย่าง"
    TENANT ||--o{ DECISION_CRITERION : "เกณฑ์ที่ตั้งก่อน"
    WORKSHEET_SUBMISSION ||--o{ SURVEY_TALLY : "ขีดนับ (ฝึก 8)"
    TENANT ||--o{ TAX_CHECK : "เช็กลิสต์ภาษี 5 ข้อ"

    COUNTERPARTY {
        uuid id PK
        uuid tenant_id FK
        text kind "supplier | customer | both"
        text name "ร้านของฝาก ก"
        integer credit_days "ให้เครดิตกี่วัน (ลูกค้า)"
    }
    SUPPLIER_QUOTE {
        uuid id PK
        uuid counterparty_id FK
        text item "เมล็ดทานตะวัน | ซองซิปพิมพ์ลาย"
        numeric unit_price
        numeric deduction_pct "หักชื้นและเศษ"
        numeric shipping_thb
        numeric min_qty
        numeric setup_fee_thb "ค่าบล็อกพิมพ์ (ครั้งแรก)"
        numeric deposit_pct
        integer lead_days
        text payment_terms
        jsonb risk_flags "เงื่อนไขเสี่ยง 6 ข้อที่ติ๊ก"
        numeric net_unit_price "ผลคำนวณ ไม่ใช่ AI"
    }
    RECEIVABLE {
        uuid id PK
        uuid sale_record_id FK
        uuid counterparty_id FK
        numeric amount_thb
        date due_date "วันที่ขาย + credit_days"
        numeric paid_thb
        text status "open | partial | paid"
    }
    STOCK_ITEM {
        uuid id PK
        uuid tenant_id FK
        text kind "raw_material | packaging | finished_good"
        text name
        uuid unit_id FK
        numeric reorder_point "สั่งเมื่อเหลือ"
        numeric unit_cost "ใช้คิดมูลค่าสต็อกในงบดุล"
        uuid product_id FK "ถ้าเป็นสินค้าสำเร็จรูป"
    }
    STOCK_COUNT {
        uuid id PK
        uuid stock_item_id FK
        date counted_on
        numeric quantity
    }
    SALES_CHANNEL {
        uuid id PK
        uuid tenant_id FK
        text name "หน้าร้าน | ร้านของฝาก | Facebook | LINE OA | TikTok"
        text role "awareness | close | repeat"
        numeric fee_pct "ค่าธรรมเนียม/GP เป็น % ของราคา"
        integer payment_days "ได้เงินภายในกี่วัน"
        numeric min_margin_per_unit "กติกากำไรต่อหน่วยขั้นต่ำ (ฝึก 5)"
    }
    PROMO_BUNDLE {
        uuid id PK
        uuid product_id FK
        uuid channel_id FK
        text name "ชุดคุ้ม B"
        integer units "ซองต่อชุด"
        numeric bundle_price
        numeric shipping_thb
        numeric box_thb
    }
    LIABILITY {
        uuid id PK
        uuid tenant_id FK
        text creditor
        numeric amount_thb
        date due_date
    }
    FINANCE_SETTING {
        uuid tenant_id PK
        numeric min_cash_thb "ค่าตั้งต้น 10,000 บาทตามใบงาน ผู้ใช้แก้ได้"
        numeric opening_cash_thb
    }
    WORKSHEET_TEMPLATE {
        text code PK "F01 ... F15"
        text version "ฉบับใบงาน"
        text pack "product (MVP แรก) | service (อนาคต)"
        text title_th
        jsonb fields "ช่องในใบงาน"
        jsonb feeds "ค่าที่ส่งต่อไปใบงานอื่น"
    }
    WORKSHEET_SUBMISSION {
        uuid id PK
        uuid tenant_id FK
        text template_code FK
        text template_version
        text source "photo | typed_file | in_app"
        jsonb answers "ค่าที่ยืนยันแล้วรายช่อง"
        text status "draft | needs_confirm | confirmed"
        timestamptz completed_at "ยกบัตรเขียว"
    }
    SCENARIO {
        uuid id PK
        uuid submission_id FK
        jsonb changes "สิ่งที่ลองเปลี่ยน"
        jsonb result "ผลคำนวณเทียบกับตอนนี้"
        text formula_version
    }
    DECISION_CRITERION {
        uuid id PK
        uuid tenant_id FK
        text metric "ชุดคุ้ม B ที่ขายได้ใน 7 วัน"
        numeric go_threshold
        timestamptz set_at "ต้องก่อนเริ่มทดลอง (G10)"
        date evaluate_on
    }
    SURVEY_TALLY {
        uuid id PK
        uuid submission_id FK
        text question
        text answer
        integer count
    }
    TAX_CHECK {
        uuid id PK
        uuid tenant_id FK
        text item_code "revenue_1_8m | separate_account | income_tax_form | ce_rights | accountant"
        boolean known
        date checked_on
    }
```

**หมายเหตุ:**
- `RECORD_ITEM.counterparty_id` ในหัวข้อ 2.2 ชี้มาที่ `COUNTERPARTY` ตารางนี้ ✅
- **ข้อมูลใบงานเก็บสองชั้น:** `WORKSHEET_SUBMISSION.answers` เก็บสิ่งที่ผู้ใช้เขียนตามใบงานไว้ทั้งแผ่น ส่วนค่าที่ระบบคำนวณต่อได้ (บิล สต็อก ลูกหนี้ ช่องทาง) แยกลงตารางของมัน เพื่อให้ใบงานอื่นอ่านจากแหล่งเดียว ตามตารางการไหลข้ามใบงาน ⚠️
- `WORKSHEET_TEMPLATE` มีฉบับ และมี `pack` ไว้เป็นจุดขยายไปชุดใบงานบริการ (AD10) ตอนนี้มีแค่ `product`
- `SCENARIO` และเกณฑ์ไปต่อ/ปรับ/หยุด คำนวณโดยเครื่องคำนวณเท่านั้น (G3, G10)

### 2.7 สื่อภาพและวิดีโอ (Media Studio) · [media-studio.md](../media-studio.md)

เพิ่ม 3 ธ.ค. 2569 ✅ ตามที่ Pat เห็นด้วยกับแนวทาง "แม่แบบ + ข้อมูลในระบบ" · Issue [#41](https://github.com/narapat/DIPROM-AIP/issues/41)–[#45](https://github.com/narapat/DIPROM-AIP/issues/45)

```mermaid
erDiagram
    TENANT ||--o| BRAND_KIT : "ชุดแบรนด์"
    BRAND_KIT }o--o| MEDIA_ASSET : "โลโก้ที่เลือก"
    MEDIA_TEMPLATE ||--o{ MEDIA_ASSET : "สร้างจากแม่แบบ"
    TENANT ||--o{ MEDIA_ASSET : has
    MEDIA_ASSET }o--o| ATTACHMENT : "รูปจริงต้นฉบับ"
    MEDIA_ASSET }o--o{ MEDIA_ASSET : "ภาพที่ใช้ในวิดีโอ"
    TENANT ||--o{ MEDIA_JOB : "งานสร้างสื่อ"
    MEDIA_JOB ||--o| MEDIA_ASSET : "ผลลัพธ์"
    MEDIA_JOB }o--o| AI_AUDIT_LOG : "ถ้าเรียกโมเดล"
    TENANT ||--o{ MEDIA_QUOTA_USAGE : "ต่อเดือน"

    BRAND_KIT {
        uuid id PK
        uuid tenant_id FK
        uuid logo_asset_id FK
        text primary_color
        text font_code "ฟอนต์ไทยจากชุดที่ระบบมี"
        jsonb contact "เบอร์โทร QR LINE"
    }
    MEDIA_TEMPLATE {
        uuid id PK
        text code "bmc | customer_card | price_tag | promo_poster | pouch_mockup | slideshow"
        int version
        text pack "product (จุดขยาย AD10)"
        text aspect_ratios "1:1 | 4:5 | 9:16 | 16:9 | A6"
        jsonb slots "ช่องข้อมูลและที่มาที่ต้องใช้"
    }
    MEDIA_ASSET {
        uuid id PK
        uuid tenant_id FK
        text kind "template_image | enhanced_photo | ai_illustration | logo | video"
        uuid template_id FK "null ถ้าไม่ได้มาจากแม่แบบ"
        uuid source_attachment_id FK "รูปจริงต้นฉบับ (G13)"
        jsonb data_snapshot "ค่าที่วางบนภาพ + รหัสที่มา (G3)"
        text data_hash "เทียบกับข้อมูลปัจจุบัน"
        boolean ai_generated "ติดป้ายและเมตาดาตา"
        text storage_key
        text sha256
        text status "ready | stale | archived"
    }
    MEDIA_JOB {
        uuid id PK
        uuid tenant_id FK
        text tier "1 | 2 | 3 | 4"
        text status "queued | running | done | failed | rejected"
        text reject_reason "คำต้องห้าม | สินค้าถูกแก้ | เกินโควตา"
        uuid ai_audit_log_id FK
    }
    MEDIA_QUOTA_USAGE {
        uuid tenant_id FK
        date month
        text tier
        int used
        int quota_limit "อ่านจาก subscription"
    }
```

**หมายเหตุ:**
- ภาพระดับ 1 **ไม่เก็บตัวเลขซ้ำเป็นข้อมูลจริง** `data_snapshot` เป็นสำเนา ณ วันสร้างไว้แสดงที่มา ส่วนข้อมูลจริงยังอยู่ที่ `promo_bundle`, `plan_section` และ `worksheet_submission` ตามหลัก AP2 เมื่อ `data_hash` ไม่ตรงกับข้อมูลปัจจุบัน ภาพเปลี่ยนเป็น `stale` และแสดงป้าย "ราคาเก่า"
- ภาพที่ AI มีส่วนสร้าง (`ai_generated = true`) ต้องมี `ai_audit_log` ที่บอกโมเดล ค่าใช้จ่าย และผลตรวจ (G12, G13)
- โควตาอ่านค่าจาก `subscription` จึงเปลี่ยนตามผู้จ่ายเงินได้โดยไม่แก้โครงสร้าง ⚠️
- ไฟล์สื่อเป็นของกลุ่ม ส่งออกและลบตามคำขอได้เหมือนข้อมูลอื่น ([#35](https://github.com/narapat/DIPROM-AIP/issues/35))

---

## 3. การแบ่งผู้เช่าและความปลอดภัยของข้อมูล (Multi-tenancy & Security)

| ทางเลือก | ข้อดี | ข้อเสีย | ข้อเสนอ |
|---|---|---|---|
| ฐานข้อมูลเดียว ตารางร่วม + `tenant_id` + RLS | ถูก ดูแลง่าย รายงานรวมสำหรับหน่วยงานทำได้ | ต้องเขียนนโยบาย RLS ให้ครบทุกตาราง | ✅ **เลือก** ⚠️ |
| แยก schema ต่อผู้เช่า | แยกชัดกว่า | ผู้เช่าเป็นพันกลุ่ม ทำ migration ยาก | ไม่เลือก |
| แยกฐานข้อมูลต่อผู้เช่า | แยกเด็ดขาด | แพงมากสำหรับวิสาหกิจชุมชน | ไม่เลือก (อาจให้ลูกค้าภาครัฐรายใหญ่ภายหลัง) |

แนวทาง RLS (ตัวอย่าง):

```sql
ALTER TABLE record ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON record
  USING (tenant_id = current_setting('app.tenant_id')::uuid);
-- แอปตั้งค่า app.tenant_id ทุกครั้งที่เริ่ม transaction จากสิทธิ์ใน membership
-- บทบาท advisor อ่านได้อย่างเดียว (นโยบาย FOR SELECT เท่านั้น) และเฉพาะ tenant ที่มี consent purpose = 'share_advisor' ยังไม่ถูกเพิกถอน
```

- **เข้ารหัส:** ทั้งดิสก์ (At rest) และการเชื่อมต่อ (TLS) · คอลัมน์อ่อนไหว (`phone`, เอกสารสิทธิ์) เข้ารหัสระดับคอลัมน์เพิ่ม ⚠️
- **ข้อมูลกลาง** (`source*`, `emission_factor`, `funding_program`, `esg_criterion`) ไม่มี `tenant_id` ผู้ใช้ทุกคนอ่านได้ แก้ได้เฉพาะบทบาท curator
- **AI:** ส่งเฉพาะข้อมูลที่จำเป็นของผู้เช่านั้นไปยังโมเดล ไม่ส่งพิกัดแปลงหรือเอกสารสิทธิ์ และเลือกผู้ให้บริการที่ไม่นำข้อมูลไปฝึกโมเดล ✅ (ข้อ 9 ใน guardrails)

### 3.1 ข้อมูลสำหรับเจ้าหน้าที่ DIPROM (Read-only Access & Data Sharing)

Pat ตอบ (2 ธ.ค. 2569) ว่าเจ้าหน้าที่ DIPROM มีความเป็นไปได้ที่จะใช้ระบบ **แบบอ่านอย่างเดียว แล้วนำข้อมูลไปใช้ต่อ** ✅ จึงออกแบบดังนี้ ⚠️

| ระดับ | เห็นอะไร | ต้องมีความยินยอมไหม |
|---|---|---|
| รายกลุ่ม | หน้าสรุปของกลุ่ม: ต้นทุน คาร์บอน ESG ความคืบหน้าแผนธุรกิจ (ไม่เห็นรูปบิล พิกัดแปลง เอกสารสิทธิ์) | ✅ ต้องมี `consent.purpose = share_advisor` |
| รายงานรวม (Aggregate) | ตัวเลขรวมต่อรุ่นอบรม/จังหวัด เช่น จำนวนกลุ่มที่ทำแผนเสร็จ คาร์บอนรวม | ไม่ระบุตัวตน แสดงเฉพาะเมื่อรวมได้ ≥ 5 กลุ่ม ⚠️ |
| ไฟล์ส่งออก | **PDF** ✅ (Pat) ประกอบด้วยตาราง คำบรรยาย และข้อมูลอื่นที่มีในระบบ ดูหัวข้อ 3.2 | ตามระดับด้านบน + บันทึกทุกครั้งที่ส่งออก |

- สร้างเป็น **มุมมอง (View) แยกสำหรับรายงาน** เช่น `advisor_tenant_summary`, `program_aggregate` ไม่ให้เจ้าหน้าที่อ่านตารางดิบ
- บันทึกการเข้าถึงและการส่งออกในตาราง `access_log` (ใคร ดูกลุ่มไหน เมื่อไร ส่งออกอะไร)
- ถ้าภายหลังมีระบบของ DIPROM ที่ต้องดึงข้อมูลอัตโนมัติ ให้เปิด API อ่านอย่างเดียวจากมุมมองเดียวกัน

### 3.2 รายงานผลงานจากการอบรม (Workshop Outcome Report) · [#24](https://github.com/narapat/DIPROM-AIP/issues/24)

**ตัวชี้วัดที่ DIPROM ต้องการ** ✅ (Pat, 2 ธ.ค. 2569): **ผู้เข้าอบรมมีผลงานจาก workshop ออกมา** เพื่อให้เจ้าหน้าที่เข้าไปส่งเสริมได้ถูกเรื่อง
**รูปแบบที่ต้องการ** ✅: **PDF** มีตาราง คำบรรยาย และข้อมูลอื่นที่มีในระบบ

ระบบนับ "ผลงาน" (Workshop Output) จากข้อมูลที่มีอยู่แล้ว ไม่ต้องให้ผู้ใช้กรอกเพิ่ม ⚠️ เกณฑ์ "ทำเสร็จ" ด้านล่างเป็นข้อเสนอ

รายการผลงานอ่านจาก `worksheet_template` ไม่ฝังตายตัว (จุดขยาย AD10) ตารางด้านล่างคือรายการของชุดใบงานสินค้า ครบ 15 แผ่น ✅

| ผลงาน (ตามใบงาน) | นับว่าเสร็จเมื่อ ⚠️ | ตารางที่ใช้ |
|---|---|---|
| ข้อมูลกลุ่ม (M0) | ชื่อ สินค้า สมาชิก มาตรฐาน ครบ | tenant, product |
| ฝึก 1 ความเสี่ยง 3 อันดับ (M2) | มีความเสี่ยงที่ให้คะแนนแล้ว + เลือก 1 เรื่อง | worksheet_submission, decision |
| ฝึก 2 ไอเดียต่อยอด (M9) | มีไอเดียที่ให้คะแนน + แผนภาพธุรกิจย่อ + เลือก 1 ไอเดีย | worksheet_submission, decision |
| ฝึก 3 สมุดจดซื้อ–ขาย (M1) | มีกติกาสต็อก และบิลยืนยันแล้วครบ 4 สัปดาห์ | stock_item, record, receivable |
| ฝึก 4 ราคาสุทธิผู้ขาย (M3) | มีข้อเสนออย่างน้อย 2 เจ้าที่คำนวณราคาสุทธิแล้ว | supplier_quote |
| ภาคค่ำ 1 ต้นทุนต่อซองและชุดโปรโมชัน (M3) | `cost_snapshot.completeness = complete` + ชุดโปรโมชัน ≥ 1 ชุด | cost_snapshot, promo_bundle |
| ฝึก 5 ช่องทาง 3 ทาง | มีช่องทางที่ตั้งค่าธรรมเนียมและวันได้เงิน ≥ 2 ช่อง | sales_channel |
| ฝึก 6 แบรนด์และข่าว (M9) | มีข้อความแบรนด์ที่ผ่านตัวตรวจคำต้องห้าม | worksheet_submission |
| ฝึก 7 ซองและบทคลิป (M9) | ซองมีคำครบ 5 อย่าง + บทคลิป 3 ส่วน | worksheet_submission |
| ฝึก 8 ทดสอบตลาด | มีเกณฑ์ที่ตั้งก่อน + ผลขีดนับ + ผลตัดสิน | decision_criterion, survey_tally |
| ภาคค่ำ 2 ภาพและคลิป (M9) | ส่งใบงานแล้ว | worksheet_submission |
| ช่วง 11 งบกำไรขาดทุน 5 บรรทัด (M5) | มีงบอย่างน้อย 1 เดือน | (คำนวณจาก record_item, cost_snapshot) |
| ฝึก 9 แผนธุรกิจ 9 ช่อง (M6) | `business_plan.status = exported` | business_plan, export_file |
| ฝึก 10 เงินสด 4 สัปดาห์ (M5) | มีแผนเงินสด 4 สัปดาห์ที่ตั้งเงินสดขั้นต่ำแล้ว | finance_setting, record, receivable |
| ฝึก 11 งบดุลและภาษี (M5) | มีงบดุลอย่างง่าย + ติ๊กเช็กลิสต์ภาษีครบ 5 ข้อ (รู้หรือไม่รู้) | stock_count, liability, tax_check |
| ช่วง 15 แผน 30 วัน (M8) | มีงาน และทำเสร็จ ≥ 1 งาน | action_plan, action_task |
| คาร์บอนและ ESG (M4) | มี carbon_result + ESG ≥ 6 ข้อมีหลักฐาน (ไม่ใช่ใบงาน แต่เป็นผลงานที่ระบบเพิ่ม) | carbon_result, esg_evidence |

**โครง PDF รายกลุ่ม** (สร้างด้วยโมดูล document ตัวเดียวกับ PDF แผนธุรกิจ)

1. หน้าปก: ชื่อกลุ่ม รุ่นอบรม จังหวัด วันที่ออกรายงาน
2. ตารางสถานะผลงาน (ตารางด้านบน) ✅ / 🟡 / ⬜ พร้อมวันที่ทำล่าสุด
3. ตัวเลขหลัก: ต้นทุนต่อหน่วย ราคาขาย กำไรต่อหน่วย คาร์บอนต่อหน่วย ยอดขายรายเดือน
4. คำบรรยายสั้นต่อหัวข้อ ร่างโดย AI ตามกฎ G1–G13 (ทุกประโยคมีที่มา)
5. **จุดที่ควรเข้าไปส่งเสริม:** ผลงานที่ยังไม่ทำ ข้อมูลที่ขาด และคำถามที่กลุ่มจดไว้ว่า "ยังไม่มีข้อมูลยืนยัน" ([#17](https://github.com/narapat/DIPROM-AIP/issues/17))
6. ภาคผนวก: รายการที่มา และข้อความ "ร่างโดยระบบจากข้อมูลของกลุ่ม"

**PDF รายรุ่นอบรม:** ตารางทุกกลุ่มที่ยินยอม × สถานะผลงาน + จำนวนกลุ่มที่ทำเสร็จต่อผลงาน เพื่อให้เจ้าหน้าที่เลือกกลุ่มที่ควรลงไปก่อน

ไม่ใส่รูปบิล พิกัดแปลง หรือเอกสารสิทธิ์ใน PDF ทุกฉบับ

## 4. วงจรชีวิตข้อมูลและการเก็บรักษา (Data Lifecycle & Retention) ⚠️

| ข้อมูล | เก็บนานเท่าไร | เมื่อผู้เช่าเลิกใช้/ขอลบ |
|---|---|---|
| รายการบิลและรูปบิล | ตลอดที่ใช้งาน + 5 ปี ⚠️ (เผื่อตรวจสอบทางบัญชี/แหล่งทุน) | ส่งออกให้ก่อน แล้วลบภายใน 30 วัน |
| พิกัดแปลงและเอกสารสิทธิ์ | ตามความยินยอม · EUDR ต้องเก็บหลักฐาน 5 ปี ⚠️ ต้องตรวจตัวบท | ลบเมื่อเพิกถอนความยินยอม ยกเว้นที่กฎหมายบังคับ |
| คำแนะนำ AI และบันทึกตรวจสอบ | 3 ปี ⚠️ | ลบพร้อมผู้เช่า เก็บเฉพาะสถิติที่ไม่ระบุตัวตน |
| คลังแหล่งอ้างอิง | ทุกฉบับ ไม่ลบ (สถานะ `superseded`) | – |
| สำรองข้อมูล (Backup) | ย้อนได้ 7–35 วัน (Point-in-time Recovery) | หมดอายุตามรอบ |

## 5. การไหลของข้อมูล (Data Flow): จากบิลหนึ่งใบ

```mermaid
flowchart LR
    IMG["📷 รูปบิล"] --> OBJ[("Object Storage")]
    IMG --> OCR["ตัวอ่านบิล"]
    OCR --> RI["record_item<br/>status=needs_confirm"]
    RI -- "ป้ากด 'ถูก'" --> RIC["record_item<br/>status=confirmed"]
    RIC --> CALC["เครื่องคำนวณ"]
    EF[("emission_factor<br/>ฉบับ อบก.")] --> CALC
    CALC --> CS["cost_snapshot"]
    CALC --> CR["carbon_result"]
    RIC --> ESG["esg_evidence<br/>E1, S1, S3"]
    CS --> AI["บริการ AI<br/>สร้างคำแนะนำ"]
    CR --> AI
    SRC[("source_chunk")] --> AI
    AI --> SUG["suggestion + citation"]
    CS --> BP["business_plan"]
    CR --> BP
    ESG --> BP
    SUG --> BP
    BP --> PDF["export_file PDF"]
```

## 6. คุณภาพข้อมูล (Data Quality Rules)

| กฎ | ตรวจที่ไหน | ที่มา |
|---|---|---|
| ช่องที่ความมั่นใจต่ำกว่าเกณฑ์ต้องถามผู้ใช้ ห้ามบันทึกเป็น `confirmed` เอง | บริการบันทึกบิล | ✅ ใบงาน "ห้ามเดา" |
| หน่วยต้องแปลงเป็นหน่วยฐานก่อนคำนวณ (ถัง 15 กก. → กก.) | เครื่องคำนวณ | ✅ [sustainability](../sustainability-esg-eudr-carbon.md) 3.3 |
| ผลคำนวณที่ขาดบางหมวดต้องมี `completeness = partial` และการ์ดแสดง 🟡 | เครื่องคำนวณ + การ์ด | ✅ guardrails ข้อ 3 |
| `source_version.valid_until` ผ่านไปแล้ว → คำแนะนำที่อ้างอิงกลายเป็น `stale` | งานตั้งเวลารายวัน | ✅ G4 |
| ตัวเลขในคำแนะนำต้องพบในข้อมูลที่อ้าง (Exact match) | ตัวตรวจ | ✅ G3 |
| วันที่รับได้ทั้ง พ.ศ. และ ค.ศ. เก็บเป็นวันที่มาตรฐาน (ISO) แสดงผลเป็น พ.ศ. ปีที่กำกวมให้ถาม | บริการนำเข้าใบงานและบิล | ✅ ใบงาน "ปีเป็น พ.ศ." + มีผู้เข้าอบรมใส่ ค.ศ. |
| ขายต่ำกว่า `floor_price` ต้องเตือนพร้อมจำนวนเงินที่เสีย | เครื่องคำนวณ | ✅ ฝึก 3 |
| ผลรวมคำตอบของแต่ละคำถามในใบขีดนับต้องเท่าจำนวนผู้ตอบ | เครื่องคำนวณ | ✅ ฝึก 8 |
| `decision_criterion.set_at` ต้องก่อนวันเริ่มทดลอง แก้หลังเห็นผลไม่ได้ (สร้างเกณฑ์ใหม่แทน) | บริการแผน | ✅ G10 |

## 7. คำถามที่ต้องตัดสินใจ (Open Questions)

1. ระยะเวลาเก็บข้อมูลจริงที่แหล่งทุนและ EUDR ต้องการ (ตอนนี้ใส่ 5 ปีเป็นค่าตั้งต้น)
2. ~~ต้องการรายงานรวมสำหรับหน่วยงานหรือไม่~~ ✅ ต้องการ: ตัวชี้วัดคือผลงานจาก workshop รูปแบบ PDF (ดูหัวข้อ 3.2 และ [#24](https://github.com/narapat/DIPROM-AIP/issues/24)) ที่ยังค้าง: เกณฑ์ "ทำเสร็จ" ของแต่ละผลงาน ควรให้ DIPROM ยืนยัน
3. นำเข้าข้อมูลจากรูปใบงานวันอบรม: ใบงานทุกรุ่นใช้แบบเดียวกันหรือไม่ (กระทบการทำแม่แบบอ่านใบงาน) · พบแล้วว่าวิทยากรมีต้นฉบับเป็นไฟล์ และใบงานมีการแก้เป็นหลายฉบับ จึงออกแบบ `worksheet_template` ให้มีฉบับ ✅ ส่วนที่ยังค้างคือจะได้แม่แบบจากวิทยากรโดยตรงได้หรือไม่ ([#29](https://github.com/narapat/DIPROM-AIP/issues/29))
