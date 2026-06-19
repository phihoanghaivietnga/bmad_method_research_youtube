---
name: Sniper 60s MVP
description: Nền tảng tóm tắt tri thức video dưới 60s với mô hình Push qua Email.
sources: PRD Nền Tảng Trung Tâm Tri Thức
colors:
  primary: '#111111'
  background: '#ffffff'
  text-main: '#333333'
  text-muted: '#888888'
  border: '#eaeaea'
  error: '#d93025'
typography:
  fontFamily: 'Inter, -apple-system, BlinkMacSystemFont, sans-serif'
  fontSize:
    body: '16px'
    small: '12px'
    h1: '24px'
spacing:
  2: '8px'
  4: '16px'
  6: '24px'
rounded:
  md: '10px'
  xl: '20px'
components:
  cta-button:
    bg: '{colors.primary}'
    text: '{colors.background}'
    radius: '{rounded.md}'
---

# Front-matter + Sources
Tài liệu định nghĩa Nhận diện Trực quan (Visual Identity) cho UI của hệ thống Sniper 60s MVP.
Nguồn tham chiếu: PRD Nền Tảng Trung Tâm Tri Thức.

## 1. Brand & Style
*   **[REQ-D01] | Trạng thái: ĐÃ CHỐT | Phong cách thiết kế:** Tối giản (Minimalist), thiết kế xoay quanh kiểu chữ (Typography-first). Lấy cảm hứng từ Medium, Substack. Không chi tiết thừa, tập trung tuyệt đối vào nội dung văn bản.
*   **[REQ-D02] | Trạng thái: ĐÃ CHỐT | Định dạng ưu tiên:** Mobile Web (Tối ưu cho thao tác một tay).

## 2. Colors
*   **[REQ-D03] | Trạng thái: ĐÃ CHỐT | Primary Action:** Sử dụng màu Đen Tuyần `{colors.primary}` tạo độ tương phản toán học tuyệt đối (21:1) trên nền trắng. Mang lại cảm giác cao cấp (Premium) thay vì cảm giác "chào mời mua hàng".
*   **[REQ-D04] | Trạng thái: ĐÃ CHỐT | Error & Alert:** Sử dụng `{colors.error}` cho các viền form hoặc dòng text cảnh báo giao dịch thất bại.

## 3. Typography & Spacing
*   **[REQ-D05] | Trạng thái: ĐÃ CHỐT | Phông chữ:** Sử dụng `{typography.fontFamily}` để đảm bảo tốc độ tải trang nhanh nhất và hiển thị sắc nét trên cả iOS lẫn Android.
*   **[REQ-D06] | Trạng thái: ĐÃ CHỐT | Padding & Margin:** Áp dụng hệ thống lưới đơn giản với `{spacing.4}` làm padding chuẩn cho các khu vực nội dung và Bottom Sheet.

## 4. Components (Thành phần giao diện)
*   **[REQ-D07] | Trạng thái: ĐÃ CHỐT | Teaser Blur Layer:** Áp dụng `backdrop-filter: blur(7px)` kết hợp với CSS gradient mask `transparent -> white` từ 40% đến 100% chiều cao của khu vực bị khóa. Chữ bên dưới biến thành vệt xám, chỉ hiển thị hình dáng Mindmap.
*   **[REQ-D08] | Trạng thái: ĐÃ CHỐT | Sticky Bottom CTA:** Container cố định ở đáy màn hình, không khóa cuộn trang. Background trong suốt (thừa hưởng từ blur layer).
*   **[REQ-D09] | Trạng thái: ĐÃ CHỐT | Payment Bottom Sheet:**
    *   Bo góc `{rounded.xl}` ở 2 mép trên. Trượt từ dưới lên.
    *   **Zone 1 (Anchor):** Text `{typography.fontSize.small}`, màu `{colors.text-muted}`.
    *   **Zone 2 (One-tap CTA):** Full-width, render UI Native của Apple Pay / Google Pay.
    *   **Zone 3 (Divider):** Line ngang mỏng màu `{colors.border}`.
    *   **Zone 4 (Text Link "Nhập thẻ tín dụng"):** Font size 14px. Trạng thái Default: `{colors.text-main}`. Trạng thái Pressed/Active: `opacity: 0.7`.
    *   **Zone 5 (Trust Signal):** `{typography.fontSize.small}`, màu `{colors.text-muted}`.

## 5. Motion & Transitions (Chuyển động)
*   **[REQ-D10] | Trạng thái: ĐÃ CHỐT | Stripe Bottom Sheet Slide:** `transform: translateY(100%)` với `transition: 300ms ease-in` khi đóng/mở.
*   **[REQ-D11] | Trạng thái: ĐÃ CHỐT | Payment Success Reveal:**
    *   Overlay đen nền: `opacity: 0`, `transition: 250ms linear`.
    *   Teaser Blur layer: `opacity: 0`, `transition: 400ms ease-out` để tạo cảm giác bức màn vén lên.
*   **[REQ-D12] | Trạng thái: ĐÃ CHỐT | Error Shake:** Rung nhẹ phần tử Bottom Sheet theo chiều ngang (X-axis) 3 lần trong 300ms khi sinh trắc học hoặc thẻ bị từ chối.