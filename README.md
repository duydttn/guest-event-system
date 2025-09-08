
# Hệ thống Quản lý Khách mời – Lễ kỷ niệm 15 năm
**Phiên bản:** 1.0  
**Ngày:** 2025-09-08  
**Mục tiêu:** Tài liệu Markdown gọn – đầy đủ để kỹ sư/agent có thể **phân tích** và **phát triển** hệ thống (không cần tra cứu thêm).

---

## 0) Phạm vi & Mục tiêu
- Quản lý khách mời, cấp phát QR/Link thiệp, gửi thiệp, thu thập **RSVP**, và **check‑in** tại sự kiện.
- Ưu tiên: dễ triển khai, hoạt động ổn định (kể cả mạng chập chờn), dễ vận hành thống kê.
- Quy mô dự kiến: 1 sự kiện, 1–5k khách mời; có thể mở rộng nhiều sự kiện.

---

## 1) Business Analysis (BA)

### 1.1. Personas & Vai trò
- **Ban tổ chức (BTC)**: quản trị danh sách khách mời, tạo thiệp, gửi link/QR, theo dõi RSVP, vận hành check‑in.
- **Khách mời**: nhận thiệp mời qua email/SMS, xem thông tin sự kiện, phản hồi tham gia, xuất trình QR tại cổng.
- **Nhân viên đón tiếp** (tuỳ chọn): quét QR để ghi nhận check‑in.

### 1.2. User Stories & Acceptance Criteria

#### A. Ban tổ chức
1. **US‑BTC‑01: Nhập/sửa khách mời**  
   *Là BTC, tôi muốn thêm mới và chỉnh sửa thông tin khách mời để quản lý chính xác.*  
   **AC (Gherkin):**  
   **Given** tôi ở màn hình "Khách mời"  
   **When** tôi bấm "Thêm mới" và nhập *Họ tên, chức vụ, tổ chức, số điện thoại, email (tuỳ)*  
   **Then** hệ thống lưu bản ghi và hiển thị khách mời trong danh sách với trạng thái **Draft**/**Active**.

2. **US‑BTC‑02: Import CSV**  
   *Là BTC, tôi muốn import danh sách khách mời từ file CSV để tiết kiệm thời gian.*  
   **AC:** kiểm tra định dạng, hiển thị báo cáo (thành công/lỗi theo dòng), cho phép tải log.

3. **US‑BTC‑03: Cấp phát QR/Link thiệp**  
   *Là BTC, tôi muốn hệ thống sinh mã QR/URL duy nhất cho mỗi khách mời để phục vụ RSVP/check‑in.*  
   **AC:** khách mời đã tồn tại → khi **Phát hành** → sinh **invite_code** duy nhất, tạo **QR** (SVG/PNG), **deep link** `/i/{code}` và gắn vào bản ghi thiệp.

4. **US‑BTC‑04: Gửi thiệp qua Email/SMS**  
   *Là BTC, tôi muốn gửi thiệp mời kèm link/QR để khách mời nhận được thông tin đầy đủ.*  
   **AC:** chọn kênh **Email/SMS/Zalo OA**, cá nhân hoá nội dung, ghi log queued/sent/failed, cho phép gửi lại.

5. **US‑BTC‑05: Theo dõi RSVP theo thời gian thực**  
   *Là BTC, tôi muốn xem số liệu Accepted/Declined/Pending để dự trù hậu cần.*  
   **AC:** dashboard realtime, lọc theo trạng thái, export CSV/Excel.

6. **US‑BTC‑06: Check‑in nhanh tại sự kiện**  
   *Là BTC, tôi muốn nhân viên quét QR để ghi nhận check‑in tức thời (≤1 giây) kể cả khi mạng chập chờn.*  
   **AC:** quét QR hợp lệ → hiển thị tên/tổ chức/giờ check‑in; ngăn trùng; hỗ trợ offline cache + đồng bộ.

7. **US‑BTC‑07: Phân quyền & nhật ký** (tuỳ chọn)  
   **AC:** vai trò *Admin/Operator/Viewer*; mọi thay đổi có audit log.

#### B. Khách mời
1. **US‑KM‑01: Xem thiệp & chương trình**  
   *Là khách mời, tôi muốn mở link/QR để xem thông tin sự kiện và lịch trình cơ bản.*  
   **AC:** trang thiệp hiển thị tên khách, công ty, thời gian/địa điểm, chương trình, nút **Tham gia**/**Từ chối**.

2. **US‑KM‑02: Gửi RSVP**  
   *Là khách mời, tôi muốn chọn Tham gia/Từ chối và để lại ghi chú (số người đi kèm) nếu cần.*  
   **AC:** lưu trạng thái *accepted/declined*, thời điểm, ghi chú; thông báo thành công; email xác nhận.

3. **US‑KM‑03: Nhận lại QR**  
   *Là khách mời, tôi muốn lưu ảnh QR hoặc thêm vào Wallet để tiện xuất trình khi check‑in.*  
   **AC:** tải ảnh PNG/SVG; (tuỳ chọn) Apple/Google Wallet Pass.

---

## 2) Mock UI (map với User Stories)

### 2.1. Admin – Phát hành & Gửi thiệp (US‑BTC‑03/04)
```
┌──────────────────────────────────────────────────────────────────────┐
│  Khách mời (Search, Filter)             [Import CSV] [Thêm mới]     │
│  [🔍 Tìm kiếm...]  Status: ☐Draft ☐Issued  Event: [15 năm...]       │
│ ──────────────────────────────────────────────────────────────────── │
│  ☐  Họ tên            Công ty            Trạng thái   RSVP   QR      │
│  ☐  Nguyễn A          ABC Corp           Draft         —      —       │
│  ☐  Trần B            XYZ Ltd            Issued        —      [👁]    │
│  ...                                                               │
│ ──────────────────────────────────────────────────────────────────── │
│  [Phát hành thiệp]  [Gửi thiệp]  Channel: (Email|SMS|Zalo)         │
│  [Xem log gửi]                                                    │
└──────────────────────────────────────────────────────────────────────┘
```
**Thành phần:** bộ lọc; bảng; nút **Phát hành thiệp** (tạo code + QR); **Gửi thiệp** (chọn kênh, nhúng QR inline); log gửi.  
**Validation:** không cho gửi khi còn *Draft*; thông báo số bản ghi thành công/thất bại; xem & tải QR.

### 2.2. Khách mời – Trang RSVP (US‑KM‑01/02)
```
┌───────────────────────────────────────────────┐
│  [Logo Sự kiện]   Lễ kỷ niệm 15 năm          │
│  Xin chào, Nguyễn A (ABC Corp)               │
│  Thời gian: 19:00  —  Địa điểm: Trung tâm X  │
│  Chương trình: [xem chi tiết▼]               │
│                                               │
│  [🧾 QR của bạn]     [Tải QR] [Thêm vào Wallet]│
│                                               │
│  Bạn có tham gia?                              │
│  ( ) Tham gia   Người đi kèm: [ 1 ]           │
│  ( ) Từ chối    Ghi chú: [................]    │
│                                               │
│  [Gửi phản hồi]                                │
│                                               │
│  *Sau khi gửi: Hiển thị trạng thái & email xác nhận* │
└───────────────────────────────────────────────┘
```
**Validation:** code không hợp lệ → trang lỗi; đã phản hồi → hiển thị trạng thái mới nhất & cho phép cập nhật; *party_size ≥ 1* khi tham gia.

### 2.3. Check‑in – PWA quét QR (US‑BTC‑06)
```
┌──────────────────────────────────────────┐
│  Check‑in – Cổng A        [⚙ Đồng bộ]   │
│  ┌────────── Camera View (QR Overlay) ───────────┐
│  │  ▓▓▓▓   ░░  ■ Focus frame  ■                  │
│  └───────────────────────────────────────────────┘
│  Kết quả:                                        │
│  ✓ Nguyễn A – ABC Corp  | 19:02:15               │
│  Trạng thái: ĐÃ CHECK‑IN (lần 1)                 │
│  [Ghi chú] [Sửa party size] [Hoàn tác]           │
│                                                  │
│  Danh sách gần đây (10):                         │
│  • Nguyễn B – 19:01:40 (Accepted)                │
│  • Trần C – 19:00:58 (Declined→Check‑in? cảnh báo)│
└──────────────────────────────────────────┘
```
**Validation:** idempotent; RSVP=Declined → cảnh báo; **Offline queue** + đồng bộ khi online.

---

## 3) Thiết kế hệ thống (Design)

### 3.1. ERD (SQLite)
**Bảng & Quan hệ (tóm tắt):**
- **event**(id, name, description, venue, start_at, end_at, created_at)
- **guest**(id, full_name, title, organization, phone, email, notes, created_at, updated_at)
- **invitation**(id, event_id→event, guest_id→guest, invite_code UNIQUE, invite_url, qr_image_path, status['draft','issued','revoked'], issued_at)
- **rsvp**(id, invitation_id→invitation, response['accepted','declined'], party_size, note, responded_at)
- **checkin**(id, invitation_id→invitation, checked_in_at, device_id, operator_user_id)
- **user**(id, name, email UNIQUE, password_hash, role['admin','operator','viewer'], created_at)
- **send_log**(id, invitation_id→invitation, channel['email','sms','zalo'], status['queued','sent','failed'], provider_msg_id, sent_at, error_msg)
- **audit_log**(id, user_id→user, action, entity, entity_id, payload_json, created_at)

**ERD (mermaid):**
```mermaid
erDiagram
  EVENT ||--o{ INVITATION : has
  GUEST ||--o{ INVITATION : has
  INVITATION ||--o{ RSVP : receives
  INVITATION ||--o{ CHECKIN : records
  USER ||--o{ CHECKIN : operates
  INVITATION ||--o{ SEND_LOG : sends
  USER ||--o{ AUDIT_LOG : writes

  EVENT { int id PK
          text name
          text description
          text venue
          datetime start_at
          datetime end_at
          datetime created_at }

  GUEST { int id PK
          text full_name
          text title
          text organization
          text phone
          text email
          text notes
          datetime created_at
          datetime updated_at }

  INVITATION { int id PK
               int event_id FK
               int guest_id FK
               text invite_code UNIQUE
               text invite_url
               text qr_image_path
               text status
               datetime issued_at }

  RSVP { int id PK
         int invitation_id FK
         text response
         int party_size
         text note
         datetime responded_at }

  CHECKIN { int id PK
            int invitation_id FK
            datetime checked_in_at
            text device_id
            int operator_user_id FK }

  USER { int id PK
         text name
         text email UNIQUE
         text password_hash
         text role
         datetime created_at }

  SEND_LOG { int id PK
             int invitation_id FK
             text channel
             text status
             text provider_msg_id
             datetime sent_at
             text error_msg }

  AUDIT_LOG { int id PK
              int user_id FK
              text action
              text entity
              int entity_id
              text payload_json
              datetime created_at }
```

**Ràng buộc & Gợi ý:** `invite_code` unique; chỉ cho check‑in nếu có invitation (và *optional* accepted); trigger cập nhật `updated_at` của guest; bật **foreign_keys=ON**, dùng **WAL** để tăng concurrency.

### 3.2. Mô hình C4

**Context:**
```mermaid
flowchart LR
  BTC[Ban tổ chức – Web Admin] -->|REST/HTTPS| API
  KM[Khách mời – Web App/PWA] -->|REST/HTTPS| API
  NV[Nhân viên – Check-in PWA] -->|REST/HTTPS| API
  API --> DB[(SQLite)]
  API --> MSG[Email/SMS Provider]
  API --> CDN[(Object Storage/CDN)]
```

**Containers:**
- **Admin Web (SPA/PWA)**, **Guest Web (Landing + RSVP)** `/i/{code}`, **Check‑in PWA** (IndexedDB offline).
- **Backend API** (Node.js/Express hoặc Python/FastAPI).
- **SQLite DB**, **Object Storage/CDN** (ảnh QR).

**Components (Backend):** Auth & RBAC (JWT); GuestService; InvitationService (sinh code, QR, gửi); RSVPController; CheckinController (idempotent, offline sync); Reporting; AuditLog.

**Implementation Notes:** URL QR dạng `https://domain/i/{invite_code}`; code 8–12 ký tự Base32/URL‑safe; migration bảng `schema_version`; idempotent check‑in với `client_uuid`.

---

## 4) API (REST)

> JSON, ISO8601, JWT cho endpoints quản trị. Mã lỗi chuẩn: 400/401/403/404/409/422/500.

### 4.1. Guests
- **POST /api/guests** → tạo khách mời  
  **Req:** `{ full_name, title, organization, phone, email, notes }`  
  **Res:** `{ id, ... }`
- **GET /api/guests?query=...&page=1&page_size=50** → danh sách/tìm kiếm  
  **Res:** `{ items:[...], total }`
- **PUT /api/guests/{id}** → cập nhật
- **DELETE /api/guests/{id}** → xoá (soft delete tuỳ chọn)
- **POST /api/guests/import** (multipart CSV)  
  **Res:** `{ inserted, updated, errors:[{row, reason}] }`

### 4.2. Invitations
- **POST /api/invitations** → phát hành thiệp cho nhiều khách  
  **Req:** `{ event_id, guest_ids:[...] }`  
  **Res:** `[{ id, invite_code, invite_url, status }]`
- **GET /api/invitations?event_id=...&status=...** → liệt kê
- **POST /api/invitations/{id}/send**  
  **Req:** `{ channel: "email|sms|zalo", with_qr_inline?: true }`  
  **Res:** `{ status: "queued|sent|failed" }`
- **GET /api/invitations/{id}/qr?format=svg|png&size=256..1024** → lấy ảnh QR (stream)  
- **POST /api/invitations/{id}/regen-qr** → tái sinh QR (không đổi invite_code)

### 4.3. RSVP (public)
- **GET /i/{invite_code}** → trả dữ liệu thiệp mời (để render trang)  
  **Res:** `{ guest, event, invitation, qr_url }`
- **POST /api/rsvp**  
  **Req:** `{ invite_code, response:"accepted|declined", party_size?, note? }`  
  **Res:** `{ ok:true, current_status, responded_at }`

### 4.4. Check‑in
- **POST /api/checkin**  
  **Req:** `{ invite_code, device_id, client_uuid }`  
  **Res:** `{ ok:true, guest, checked_in_at }`
- **GET /api/checkin?event_id=...** → báo cáo realtime

### 4.5. Events & Stats
- **POST /api/events**  
- **GET /api/events/{id}/stats**  
  **Res:** `{ rsvp:{accepted, declined, pending}, checkin:{checked_in, not_yet} }`

---

## 5) Tích hợp QR Code (Library & Flow)

### 5.1. Lựa chọn thư viện
- **Node.js:** `qrcode` (NPM) – xuất SVG/PNG/DataURL, stream file.
- **Python:** `segno` (không phụ thuộc PIL) hoặc `qrcode[pil]` – SVG/PNG.
- **Quét (client):** ZXing / `jsQR` (PWA check‑in).

### 5.2. Quy tắc & Bảo mật
- **Stateless QR:** chỉ chứa URL/`invite_code`, không lộ PII; xác thực ở backend.
- **Entropy:** mã 10 ký tự Base32/URL‑safe (~50–60 bit); đủ an toàn cho 10k+ thiệp.
- **Rate limit** endpoints công khai; **CDN** cho ảnh QR; **cache** nếu render on‑the‑fly.

### 5.3. Sequence rút gọn
1) BTC **Phát hành** → sinh `invite_code` + render QR → lưu/cached → cập nhật invitation.  
2) BTC **Gửi** → chèn deep link + (tuỳ) QR inline → gửi qua provider.  
3) Khách **RSVP** → backend ghi `rsvp`.  
4) Cổng **Check‑in** → quét QR → `/api/checkin` → idempotent.

### 5.4. Snippet tham khảo
**Node.js (Express) với `qrcode`:**
```js
import QRCode from 'qrcode';
import { nanoid } from 'nanoid';

export async function issueInvitation(eventId, guestId) {
  const inviteCode = nanoid(10);
  const inviteUrl = `https://domain/i/${inviteCode}`;
  const svg = await QRCode.toString(inviteUrl, { type: 'svg', errorCorrectionLevel: 'M' });
  // Lưu: invite_code, invite_url, qr_format='svg', qr_svg_text (tuỳ chiến lược)
  return { inviteCode, inviteUrl, svg };
}

app.get('/api/invitations/:id/qr', async (req, res) => {
  const { format = 'svg', size = 512 } = req.query;
  const invitation = await db.getInvitation(req.params.id);
  const url = invitation.invite_url;
  if (format === 'png') {
    res.type('png');
    await QRCode.toFileStream(res, url, { width: Number(size), errorCorrectionLevel: 'M' });
  } else {
    const svg = await QRCode.toString(url, { type: 'svg', errorCorrectionLevel: 'M' });
    res.type('svg').send(svg);
  }
});
```

**Python (FastAPI) với `segno`:**
```python
import segno
from fastapi import FastAPI, Response
import base64

app = FastAPI()

@app.get('/api/invitations/{inv_id}/qr')
def get_qr(inv_id: int, format: str = 'svg', size: int = 8):
    invite_url = get_invite_url_from_db(inv_id)
    qr = segno.make(invite_url, error='m')
    if format == 'png':
        data_uri = qr.png_data_uri(scale=size)
        return Response(content=base64.b64decode(data_uri.split(',')[1]), media_type='image/png')
    else:
        svg = qr.svg_xml(scale=size)
        return Response(content=svg, media_type='image/svg+xml')
```

---

## 6) Quy trình vận hành (End‑to‑End)
1) **Nhập khách mời** (thủ công/CSV) → validate, audit log.  
2) **Phát hành & Gửi QR/Link** → sinh `invite_code`, QR, gửi qua Email/SMS, ghi `send_log`.  
3) **RSVP** → khách mở link/QR, xem thiệp & chương trình, chọn Tham gia/Từ chối → backend ghi `rsvp` → dashboard realtime.  
4) **Check‑in** → PWA quét QR, xác minh & ghi `checkin` (offline‑first), ngăn trùng, hiển thị cho BTC.

---

## 7) Phi chức năng (NFR)
- **Bảo mật:** JWT cho admin; TLS; hạn chế brute‑force; audit log; không lộ PII trong QR/URL.  
- **Hiệu năng:** check‑in ≤ 1s; RSVP API P95 ≤ 300ms; import CSV 5k dòng < 60s.  
- **Khả dụng:** backup DB hàng ngày; healthcheck `/healthz`; giám sát (log, metrics).  
- **Khả mở rộng:** có thể chuyển SQLite → Postgres; tách Notification Service; dùng CDN cho ảnh QR.  
- **Khả dụng Offline:** PWA check‑in có queue, đồng bộ khi online.

---

## 8) Test Plan (tóm tắt)
- **RSVP:** valid/invalid code; accepted/declined; cập nhật phản hồi; email xác nhận.  
- **Check‑in:** quét hợp lệ; quét trùng; RSVP=Declined; offline→online de‑dup theo `client_uuid`.  
- **Import CSV:** file đúng/ sai mẫu; báo lỗi theo dòng; idempotency khi import lặp.  
- **Bảo mật:** rate-limit; JWT roles; không liệt kê khách qua đoán code.  
- **API Contract:** schema / trường bắt buộc / mã lỗi.

---

## 9) Triển khai & Cấu hình
- **Env:** `APP_URL`, `JWT_SECRET`, `DB_PATH`, `MAIL_PROVIDER_KEY`, `SMS_PROVIDER_KEY`, `CDN_BUCKET`, `RATE_LIMIT_*`.  
- **Build:** Docker multi-stage; bật `PRAGMA journal_mode=WAL` khi khởi tạo SQLite.  
- **Migrate:** versioned SQL scripts; seeding event mẫu.

---

## Phụ lục

### A) CSV mẫu
```csv
full_name,title,organization,phone,email
Nguyen Van A,Director,ABC Corp,0901234567,a.nguyen@abc.com
Tran Thi B,Manager,XYZ Ltd,0902345678,b.tran@xyz.com
```

### B) OpenAPI 3 (rút gọn)
```yaml
openapi: 3.0.3
info:
  title: Guest Invitation API
  version: 1.0.0
paths:
  /api/guests:
    post:
      summary: Create guest
    get:
      summary: List/search guests
  /api/invitations:
    post:
      summary: Issue invitations
  /api/invitations/{id}/send:
    post:
      summary: Send invitation
  /api/invitations/{id}/qr:
    get:
      summary: Get QR image
  /api/rsvp:
    post:
      summary: Submit RSVP
  /api/checkin:
    post:
      summary: Check-in
```

---

**Kết luận:** Tài liệu này gom toàn bộ BA, Mock UI, ERD, C4, API, tích hợp QR, quy trình E2E, NFR, Test Plan – sẵn sàng cho đội phát triển bắt tay triển khai.
