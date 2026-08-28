# Khanom House — Production Hardening Report

เอกสารนี้สรุปงานตรวจสอบและ hardening ของ Khanom House บน branch `fix/production-hardening-20260827` และ PR [#1](https://github.com/banksaisuoy/khanom-house/pull/1) โดยคงฟังก์ชันเดิมและไม่แก้ `main`

## สถานะ source

| รายการ | ค่า |
|---|---|
| Remote PR head | `b02b5163fa6706c3851ffc394b7a4135eb4eec12` |
| Local handoff head | `be2372cc4a949fddc5830a38347482919cc56471` |
| Handoff bundle | [Google Drive รุ่น 2026-08-28.4](https://drive.google.com/drive/folders/10feI_U8qb_XixTdr6XUVqU-vYb_7vigI) |
| Master report | [FINAL_REPORT_TH.md ใน Drive](https://drive.google.com/drive/folders/10feI_U8qb_XixTdr6XUVqU-vYb_7vigI) |

Remote branch มี source hardening หลักแล้ว ส่วน local handoff head มี PostgreSQL workflow patch เพิ่มเติมที่ยัง push ไม่ได้ เพราะ credential ปัจจุบันไม่มีสิทธิ์เขียน `.github/workflows/ci.yml` ต้องใช้ credential ที่มี `Contents: Read and write` และ `Workflows: Read and write`

## การแก้ไขด้าน POS และ payment safety

ปรับ POS ให้ aggregate duplicate items, คำนวณราคาจาก server, จำกัด discount ตาม policy, ปฏิเสธ underpaid cash และ split payment ที่ยอดไม่ครบ ปรับ public non-cash order ให้เริ่มเป็น `PENDING/UNPAID` จนกว่าจะมีการยืนยันการชำระเงินจริง เพิ่ม flash-sale compare-and-swap เพื่อควบคุม stock และปรับ PromptPay QR ให้ใช้ configuration จาก environment แทนค่าที่ฝังใน source

เพิ่ม login rate limit และแก้ refund return stock ให้คืนตาม branch scope ที่ถูกต้อง เพิ่ม regression tests ครอบคลุม duplicate items, server pricing, discount limit, underpayment, split payment, flash-sale concurrency, payment state และ stock isolation เพิ่ม `.env.example` ที่ไม่มี credential จริง และปรับ `next start` ให้ตรงกับ output ที่ project สร้างจริง

## Verification

| Gate | ผลล่าสุด |
|---|---|
| PostgreSQL integration tests | 84 tests ผ่านบน isolated test DB |
| Typecheck | ผ่าน |
| Lint | 0 errors, 7 warnings |
| Production build | ผ่านด้วย build-only values |
| Runtime smoke | `/api/health` HTTP 200 ด้วย `next start` |

คำสั่งและ environment ตัวอย่างอยู่ใน `delivery/VERIFICATION.md` ของ handoff bundle ห้ามใช้ database หรือ secret ของ sandbox เป็น production configuration

## GitHub CI blocker

CI run เดิม [33095075517](https://github.com/banksaisuoy/khanom-house/actions/runs/33095075517) ล้มที่ Prisma `db push` เพราะ workflow เก่าส่ง `DATABASE_URL=file:./prisma/test.db` ให้ schema ที่ใช้ PostgreSQL ทำให้ Prisma แจ้งว่า URL ต้องขึ้นต้นด้วย `postgresql://` หรือ `postgres://`

local workflow patch เปลี่ยนเป็น PostgreSQL 16 service, ใช้ CI-only URL, ตั้งค่า session/auth/PromptPay placeholder และคง quality gates ไว้ แต่ยังไม่สามารถ push workflow ขึ้น GitHub ได้จนกว่าจะมี Workflows permission ห้ามแก้ปัญหาด้วยการสลับกลับ SQLite หรือใช้ `|| true` กลบ failure

## Production blockers ที่ต้องทำจริง

ระบบยังไม่มี payment-provider webhook ที่ตรวจ signature และยอดเงินจริงแบบ end-to-end จึงห้ามประกาศว่า PromptPay หรือ payment flow verified ใน production ต้องเลือก provider, ออกแบบ signed webhook, idempotency, replay protection, reconciliation และสถานะ order ที่ชัดเจนก่อนเปิดรับเงินจริง

นอกจากนี้ต้องมี scheduled/job-based expiry สำหรับ pending unpaid reservations เพื่อยกเลิกอย่าง atomic, คืน stock และ reverse loyalty ตาม policy พร้อมเพิ่ม tests เรื่อง expiry และ idempotency ต้องตั้งค่า PostgreSQL migration/backup/restore, auth secrets, CORS/domain/HTTPS, storage, monitoring/alerts, rate limiting และ rollback plan

ห้าม merge PR อัตโนมัติ ให้เจ้าของงานตรวจ CI workflow, payment provider และ deployment environment ก่อนยืนยัน merge
