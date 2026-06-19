---
stepsCompleted: ["validate-prerequisites", "extract-requirements"]
inputDocuments:
  - "_bmad-output/planning-artifacts/prd.md"
  - "_bmad-output/planning-artifacts/DESIGN.md"
  - "_bmad-output/planning-artifacts/EXPERIENCE.md"
  - "_bmad-output/planning-artifacts/findings.md"
  - "_bmad-output/planning-artifacts/brainstorming-report.md"
  - "_bmad-output/planning-artifacts/architecture/00-overview.md"
  - "_bmad-output/planning-artifacts/architecture/01-technical-integration.md"
  - "_bmad-output/planning-artifacts/architecture/02-data-architecture.md"
  - "_bmad-output/planning-artifacts/architecture/03-ai-pipeline.md"
  - "_bmad-output/planning-artifacts/architecture/04-frontend-integration.md"
---

# Nền Tảng Trung Tâm Tri Thức "Sniper 60s" - Epic Breakdown

## Overview

This document provides the complete epic and story breakdown for the "Sniper 60s" MVP, decomposing the requirements from the PRD, UX Design, and Architecture requirements into implementable stories.

## Requirements Inventory

### Functional Requirements

- **FR-1**: Đăng ký Chủ đề - Cho phép user Free chọn 1 chủ đề. User Premium chọn không giới hạn.
- **FR-2**: Phân phối Broadcast - Hệ thống gửi chung 1 bộ 3 video/ngày cho toàn bộ user cùng chủ đề lúc 7:00 AM. Trích xuất nội dung từ DB, không gọi lại LLM.
- **FR-3**: Magic Link Auth - Click từ email tự động tạo JWT session. Magic Link token chỉ có TTL (Time-To-Live) đúng 24 giờ. Hết 24h, link hết hạn, user phải nhập email để lấy link mới.
- **FR-4**: Teaser Paywall - Kích hoạt tại bài thứ 3. Cắt ngay dưới phần Hook. Bộ đếm lượt đọc gắn với `User_ID`, đếm tổng bài đọc trong ngày và tự động Reset về 0 vào đúng 00:00 hàng ngày (theo local time của user).

### Non-Functional Requirements

- **NFR-1**: Free-to-Paid Conversion - 3% - 5% tổng lượng người dùng Free chuyển đổi.
- **NFR-2**: D7 Retention Rate - Tỷ lệ quay lại đọc email hoặc app sau 7 ngày.
- **NFR-3**: Paywall Hit Rate - Đo lường tỷ lệ đụng bài 3 (chất lượng nội dung níu chân user).
- **NFR-4**: Paywall Button CTR - Tỷ lệ bấm Upgrade khi đụng màn hình mờ.
- **NFR-5**: Bounce Rate tại Paywall - Thoát trang trong 3s sau khi đụng tường thu phí.

### Additional Requirements

- **AR-1**: Stripe Webhook Idempotency - Webhook logs lưu vào bảng riêng `webhook_logs` với `stripe_event_id` UNIQUE để tránh duplicate processing.
- **AR-2**: Database Transactions - Toàn bộ processing payment sử dụng BEGIN/COMMIT/ROLLBACK để đảm bảo atomicity.
- **AR-3**: Whisper Cost Cap - Giới hạn gọi API Whisper ($0.006/video) tối đa 10 video/chủ đề/ngày. Vượt ngưỡng này, tự động drop các video không có phụ đề.
- **AR-4**: LLM Cost Cap - Giới hạn trích xuất Hook/Core/Cliffhanger cho tối đa 5-7 video/chủ đề/ngày.
- **AR-5**: Event Logging tách biệt - Toàn bộ các chỉ số vi mô (Paywall Hit, Button CTR, Session time) ghi vào bảng riêng `analytics` schema, không ảnh hưởng Core DB.
- **AR-6**: Lazy Reset Logic - Bộ đếm lượt đọc reset về 0 theo timezone của user, không reset đồng loạt lúc 00:00 UTC.
- **AR-7**: Global 401 Handler - Fetch Wrapper toàn cục bắt tất cả lỗi 401 và trigger session expired state.
- **AR-8**: Session Expired Sheet UI - Giao diện form nhập email để nhận link mới khi phiên hết hạn.

### UX Design Requirements

- **UX-DR1**: Minimalist design, Typography-first - Lấy cảm hứng từ Medium, Substack. Không chi tiết thừa, tập trung tuyệt đối vào nội dung văn bản.
- **UX-DR2**: Mobile-first - Giao diện ưu tiên trải nghiệm cuộn dọc, tối ưu cho thao tác một tay.
- **UX-DR3**: Primary color #111111 (Black) - Tạo độ tương phản toán học tuyệt đối (21:1) trên nền trắng, mang lại cảm giác cao cấp (Premium).
- **UX-DR4**: Teaser Blur Layer - `backdrop-filter: blur(7px)` kết hợp với CSS gradient mask `transparent -> white` từ 40% đến 100% chiều cao.
- **UX-DR5**: Sticky Bottom CTA - Container cố định ở đáy màn hình, không khóa cuộn trang. Background trong suốt.
- **UX-DR6**: Payment Bottom Sheet - Bo góc 20px ở 2 mép trên, trượt từ dưới lên với animation 300ms.
- **UX-DR7**: Motion & Transitions - Stripe Bottom Sheet slide (300ms), Payment Success Reveal (800ms sequence), Error Shake (300ms, 3 times).
- **UX-DR8**: Voice and Tone - Điềm tĩnh, tự tin, tôn trọng thời gian của người dùng. Không dùng thông báo Toast thừa thãi.

### FR Coverage Map

| FR | Epic | Mô tả |
|----|------|-------|
| FR-1 | Epic 1: User Onboarding & Authentication | Topic subscription gắn với Magic Link auth, Topic Management UI |
| FR-2 | Epic 3: Content Distribution | Broadcast email 3 videos/ngày |
| FR-3 | Epic 1: User Onboarding & Authentication | Magic Link verification, JWT session |
| FR-4 | Epic 2: Core Reading Experience & Premium Access | Teaser paywall ở bài thứ 3, read count reset, Core Reading UI với Progress Indicator |

### Non-FR Requirements Mapping

| Requirement | Epic | Mô tả |
|-------------|------|-------|
| NFR-1 to NFR-5 | Epic 5: Analytics & Metrics | Tất cả metrics đo lường chuyển đổi |
| AR-1, AR-2 | Epic 4: Payment Processing | Stripe webhook idempotency, transactions |
| AR-3, AR-4 | Epic 6: AI Content Pipeline | Cost cap cho Whisper và LLM API |
| AR-5, AR-6 | Epic 4, Epic 5 | Event logging tách biệt, lazy reset logic |
| AR-7, AR-8 | Epic 1 | Global 401 handler, session expired sheet |
| UX-DR1 to UX-DR8 | Epic 2, Epic 4 | UI components cho paywall, payment, auth |
| REQ-E08, REQ-E09, REQ-E10 | Epic 4: Payment Processing | Payment Fallback Logic, Error State, Offline State |
| REQ-16 | Epic 6: AI Content Pipeline | Manual Seeding UI cho Ops trong tuần đầu MVP |

## Epic List

<!-- Epic list will be populated in Step 2: Design Epic List -->

## Epic 1: User Onboarding & Authentication

**Epic Goal**: Cung cấp trải nghiệm onboarding siêu tốc không cần mật khẩu, giúp user truy cập nội dung chỉ trong vài giây sau khi click link từ email.

**User Outcome**: Sau khi nhận email Daily Digest, user có thể click vào "Read full" và tự động đăng nhập vào hệ thống chỉ với 1 click, không cần nhập email/password.

**FRs covered**: FR-1 (Topic Subscription), FR-3 (Magic Link Auth)

**Technical Requirements**:
- Magic Link verification trên server (Next.js API Route)
- JWT session creation với TTL 7 ngày
- Cookie-based authentication
- Fetch Wrapper global 401 handler
- Session Expired Sheet UI (form nhập email để nhận link mới)
- **Topic Management UI**: Màn hình Onboarding cho Free tier (chọn 1 topic) và Topic Settings cho Premium tier

**UX Requirements**:
- UX-DR7: Magic Link auto-redirect < 3s
- UX-DR8: Voice and tone điềm tĩnh, không thông báo thừa
- UX-DR2: Mobile-first cho Topic Management UI

**Implementation Notes**:
- Free tier: 1 màn hình chọn topic duy nhất
- Premium tier: Settings page để thêm/bớt topic không giới hạn

---

## Epic 2: Core Reading Experience & Premium Access

**Epic Goal**: Cung cấp trải nghiệm đọc nội dung "Sniper 60s" với cấu trúc 3 Zones (Hook -> Core Mindmap -> Cliffhanger) và cơ chế Teaser Paywall dựa trên hiệu ứng Zeigarnik, khuyến khích chuyển đổi Free-to-Premium.

**User Outcome**: User đọc mượt mà bài 1, 2 với trải nghiệm đọc hoàn hảo. Bài thứ 3 hiển thị Core Mindmap bị làm mờ với CTA nâng cấp. Khi nâng cấp, lớp mờ biến mất ngay lập tức (< 800ms).

**FRs covered**: FR-4 (Teaser Paywall)

**Technical Requirements**:
- Read count check mỗi khi mở bài viết
- Lazy reset logic theo timezone user
- Stripe Checkout integration (Apple Pay / Google Pay One-tap)
- WebSocket event trigger khi payment succeeded
- Frontend Zustand stores: `paywallStore`, `userState`
- **Core Reading UI**: Render cấu trúc 3 Zones (Hook -> Core Mindmap -> Cliffhanger)
- **Progress Indicator**: Thanh tiến trình chạy theo thao tác cuộn trang (scroll), không phải đồng hồ đếm ngược

**UX Requirements**:
- UX-DR1: Minimalist, Typography-first cho content reading
- UX-DR2: Mobile-first, cuộn dọc
- UX-DR4: Teaser Blur Layer với backdrop-filter blur(7px)
- UX-DR5: Sticky Bottom CTA không khóa cuộn trang
- UX-DR6: Payment Bottom Sheet với Apple/Google Pay
- UX-DR7: Motion & Transitions (800ms reveal sequence)
- UX-DR8: No toast notifications, clean UI

---

## Epic 3: Content Distribution (Daily Digest)

**Epic Goal**: Triển khai hệ thống phân phối nội dung hàng ngày theo mô hình Broadcast, gửi chung 1 bộ 3 video cho toàn bộ user cùng chủ đề.

**User Outcome**: User nhận email Daily Digest lúc 7:00 AM chứa 3 bản tóm tắt video tốt nhất theo chủ đề họ đăng ký, mỗi ngày đều có nội dung mới.

**FRs covered**: FR-2 (Phân phối Broadcast)

**Technical Requirements**:
- Cron job chạy lúc 6:00 AM (AI Worker) để curation content
- AI Pipeline: YouTube API -> Whisper -> LLM Extraction
- Storage content vào PostgreSQL `content` table
- SendGrid broadcast email lúc 7:00 AM

**UX Requirements**:
- UX-DR1: Typography-first design cho email content preview
- UX-DR2: Mobile-first email layout

---

## Epic 4: Payment Processing & Billing

**Epic Goal**: Triển khai hệ thống thanh toán Stripe an toàn, idempotent, với webhook xử lý subscription updates, bao gồm đầy đủ logic fallback và xử lý lỗi để đảm bảo user không bị kẹt ở màn hình mờ.

**User Outcome**: User nâng cấp Premium chỉ với 1 click qua Apple Pay hoặc Google Pay, hoặc điền form thẻ tín dụng nếu thiết bị không hỗ trợ. Hệ thống xử lý payment và cập nhật subscription ngay lập tức. Nếu lỗi, user nhận phản hồi rõ ràng và có thể thử lại.

**Technical Requirements**:
- Stripe Checkout Sessions (Hosted Checkout UI)
- Webhook `/api/webhook/stripe` với idempotency check
- Database transaction (BEGIN/COMMIT/ROLLBACK)
- webhook_logs table cho audit trail
- WebSocket events cho frontend real-time update
- **Payment Fallback Logic**: Check `window.ApplePaySession` / `Payment Request API`
  - Nếu hỗ trợ: Show One-tap (Zone 2) làm primary, ẩn Form Thẻ (Zone 4) ở dạng accordion
  - Nếu không hỗ trợ: Ẩn Zone 2, tự động Expand Zone 4 làm default
- **Error State (Thẻ từ chối / FaceID lỗi)**:
  - Shake animation 300ms, 3 lần (X-axis)
  - Hiển thị text đỏ `{colors.error}`: "Giao dịch không thành công. Vui lòng thử lại."
  - Reset nút CTA về trạng thái ban đầu sau error
- **Offline/Timeout State**: Hiển thị text màu `{colors.error}`: "Vui lòng kiểm tra lại kết nối mạng."

**UX Requirements**:
- UX-DR6: Payment Bottom Sheet trượt từ dưới lên
- UX-DR7: Motion & Transitions (800ms reveal sequence)
- UX-DR8: "Hủy bất kỳ lúc nào" trust signal
- UX-DR3: Error color `{colors.error}` (#d93025) cho thông báo lỗi
- REQ-E08: Error State với Shake animation 300ms, 3 lần
- REQ-E09: Offline/Timeout State
- REQ-E10: Payment Fallback Logic (Apple Pay → Form thẻ)

---

## Epic 5: Analytics & Metrics Tracking

**Epic Goal**: Thu thập các chỉ số vi mô (micro-metrics) để đo lường hiệu quả chuyển đổi và chất lượng nội dung.

**User Outcome**: Đội ngũ sản phẩm có thể theo dõi:
- D7 Retention Rate
- Free-to-Paid Conversion (3%-5%)
- Paywall Hit Rate (chất lượng nội dung)
- Paywall Button CTR
- Bounce Rate tại Paywall (<3s)

**Technical Requirements**:
- Analytics schema riêng (paywall_hits, button_ctr, bounce_rate, session_time)
- Event logging tách biệt khỏi Core DB
- Auto-purge policy (30 ngày)

**UX Requirements**:
- None (backend only)

---

## Epic 6: AI Content Pipeline

**Epic Goal**: Triển khai Reverse Funnel Curation để tối ưu chi phí API, đảm bảo dữ liệu đầu vào sắc nét trong giai đoạn launching MVP. Bao gồm cả logic tự động và manual seed cho đội ngũ Ops.

**User Outcome**: Mỗi ngày, hệ thống tự động tìm kiếm, lọc và trích xuất Hook/Core/Cliffhanger cho các video chất lượng nhất từ 20-30 kênh hạt giống, đảm bảo chi phí AI ổn định. Trong tuần đầu MVP, Ops có thể hardcode danh sách Seed Channels để Force run AI Worker.

**Technical Requirements**:
- YouTube Data API filter (viewCount > 100, publishTime < 24h)
- Whisper Cost Cap (10 calls/day/topic, $0.006/video)
- LLM Cost Cap (5-7 videos/day/topic)
- AI Cost Logs table tracking
- **Manual Seeding UI (Ops)**: Giao diện nhập cứng (hardcode) danh sách Seed Channels vào Database cho tuần đầu MVP
  - Force run tùy chọn cho AI Worker
  - Danh sách channels không qua YouTube Data API tự động quét
  - Giảm nhiễu (noise) trong giai đoạn chứng minh giá trị sản phẩm
- **Fallback Mechanism**: Nếu không có manual seed, sử dụng YouTube Data API tự động quét như bình thường

**UX Requirements**:
- None (Ops backend only)

---

## Next Steps

**Chọn tùy chọn:**
- [A] Advanced Elicitation (dành cho người muốn suy nghĩ sâu hơn)
- [P] Party Mode (đa tác giả thảo luận)
- [C] Continue (tiến sang bước tạo User Stories)

> **Lưu ý**: Để tiếp tục, vui lòng chọn [C] để em tải file step-03-create-stories.md và bắt đầu tạo User Stories chi tiết.