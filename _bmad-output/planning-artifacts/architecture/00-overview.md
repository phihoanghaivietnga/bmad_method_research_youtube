# Kiến Trúc Hệ Thống - Nền Tảng Trung Tâm Tri Thức "Sniper 60s"

**Trạng thái:** FINAL (Đã khóa sổ)  
**Người thiết kế:** Winston (System Architect)  
**Cập nhật lần cuối:** 2026-06-17

---

## 1. Tổng Quan Kiến Trúc

### 1.1. Mục Tiêu Thiết Kế

| Mục tiêu | Mức độ ưu tiên | Giải thích |
|----------|----------------|------------|
| **Speed-first (MVP)** | Cao | Onboarding Magic Link < 3s, Paywall mở khóa < 800ms |
| **Cost-optimized** | Cao | Reverse Funnel Curation + Cost Cap Whisper API |
| **Data integrity** | Cao | Database transactions cho Stripe Webhook |
| **Scalability** | Trung bình | Modular Monolith để dễ tách microservice sau này |

---

### 1.2. Kiến Trúc Tổng Thể

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLIENT LAYER                                   │
│  ┌──────────────────────────────┐  ┌──────────────────────────────────┐    │
│  │     Next.js (SPA)            │  │    Email (Daily Digest)          │    │
│  │  - Mobile-first design       │  │  - Magic Link (no login)         │    │
│  │  - Zustand State Mgmt        │  │  - 3 Snipers/day               │    │
│  │  - Zeigarnik Paywall         │  │  - Redirect to Web App         │    │
│  └──────────────────────────────┘  └──────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           API GATEWAY LAYER                                 │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                   Next.js API Routes (Server Actions)                 │  │
│  │  - Auth (JWT + Magic Link)                                            │  │
│  │  - Stripe Integration (One-tap)                                       │  │
│  │  - Fetch Wrapper (401 handling)                                       │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                    ┌─────────────────┼─────────────────┐
                    ▼                 ▼                 ▼
┌─────────────────────────────┐ ┌───────────────┐ ┌─────────────────────────┐
│      CORE SERVICE           │ │ AI WORKER     │ │   EVENT LOGGING         │
│  (Modular Monolith)         │ │ (Python Cron) │ │   (Separate Schema)   │
│                             │ │               │ │                       │
│  ┌───────────────────────┐  │ │ ┌──────────┐ │ │ ┌───────────────────┐ │
│  │ Auth Module           │  │ │ │ YouTube  │ │ │ │ paywall_hits      │ │
│  │ - JWT Session Mgmt    │  │ │ │ API      │ │ │ │ button_ctr        │ │
│  │ - Magic Link          │  │ │ │ Filter   │ │ │ │ bounce_rate       │ │
│  │ - Stripe Webhooks     │  │ │ │ 80% drop │ │ │ │ session_time      │ │
│  └───────────────────────┘  │ │ └──────────┘ │ │ └───────────────────┘ │
│                             │ │              │ │                       │
│  ┌───────────────────────┐  │ │ ┌──────────┐ │ │ ┌───────────────────┐ │
│  │ Content Module        │  │ │ │ Whisper  │ │ │ │ user_states       │ │
│  │ - Article Storage     │  │ │ │ ($0.006) │ │ │ │ - User_ID         │ │
│  │ - Premium Access      │  │ │ │ Cost Cap │ │ │ │ - Read Count      │ │
│  │ - User Subscription   │  │ │ │ 10/day   │ │ │ │ - Timezone        │ │
│  └───────────────────────┘  │ │ └──────────┘ │ │ │ - Reset (00:00)   │ │
│                             │ │ ┌──────────┐ │ │ └───────────────────┘ │
│  ┌───────────────────────┐  │ │ │ LLM API  │ │ │ ┌───────────────────┐ │
│  │ Analytics Module      │  │ │ │ (5-7)    │ │ │ │ event_logs        │ │
│  │ - Read Count Reset    │  │ │ │ Extract  │ │ │ │ (Dedicated)       │ │
│  │ - Paywall Logic       │  │ │ │ Hook/Core│ │ │ │                 │ │
│  └───────────────────────┘  │ │ │ Cliffh.  │ │ │ │                 │ │
│                             │ │ └──────────┘ │ │ │                 │ │
│  ┌───────────────────────┐  │ └───────────────────────────────┘ │
│  │ Database (PostgreSQL) │  └────────────────────────────────────┘
│  │ - users               │
│  │ - subscriptions       │
│  │ - content             │
│  │ - transactions        │
│  │ - webhook_logs        │
│  └───────────────────────┘
```

---

## 2. Kỹ Thuật Số Liệu

### 2.1. Stack Công Nghệ

| Layer | Công nghệ | Lý do chọn |
|-------|----------|-------------|
| **Frontend** | Next.js (App Router) | SSR/SSG cho SEO, React Server Components cho performance, built-in API Routes |
| **State Management** | Zustand | Lightweight, ít boilerplate, perfect cho MVP |
| **Backend (Core)** | Node.js + TypeScript | TypeScript cho type safety, async I/O cho webhook, ecosystem phong phú |
| **Backend (AI Worker)** | Python 3.12 | Google API Client, Whisper, LLM libraries |
| **Database** | PostgreSQL 16 | ACID compliance, JSONB for webhook_logs, extensions (pg_cron) |
| **Deployment** | Vercel (Frontend) + Railway/Render (Backend) | Free tier đủ cho MVP, CI/CD tích hợp |
| **Monitoring** | Sentry (Error tracking) + Grafana (Metrics) | MVP cost-effective |

### 2.2. Thiết Kế Database

**Cấu trúc:** Single PostgreSQL database, 2 schemas:
- `core` - Data giao dịch (users, subscriptions, content, webhook_logs)
- `analytics` - Event logs (paywall_hits, button_ctr, bounce_rate, session_time)

**Lý do:** Giữ chi phí thấp (một database thay vì hai), tách biệt logic đọc/ghi để tránh lock.

---

## 3. Luồng Dữ Liệu Cốt Lõi

### 3.1. Onboarding Magic Link

```
User Click Magic Link in Email
        ↓
Next.js: /login/[token] route
        ↓
Server Action: verifyMagicLink(token)
        ↓
1. Check token TTL (24h)
2. Find user by token
3. Create JWT session
        ↓
Return: { user, token, redirect: '/dashboard' }
        ↓
Frontend: Set JWT cookie + Redirect
```

**Cost:** < 100ms (cache token trên Redis nếu scale)

---

### 3.2. Stripe Payment Flow (One-tap Apple/Google Pay)

```
User Click "Upgrade"
        ↓
Next.js: POST /api/stripe/checkout
        ↓
1. Validate JWT
2. Create Stripe Session (price: $9/month)
3. Return clientSecret
        ↓
Frontend: Open Stripe Hosted Checkout (Apple/Google Pay UI)
        ↓
Stripe: Process payment
        ↓
Stripe Webhook: payment_intent.succeeded
        ↓
Next.js: POST /api/webhook/stripe
        ↓
1. Verify signature
2. Check idempotency (webhook_logs)
3. BEGIN TRANSACTION
   ├─ INSERT webhook_logs (status: 'processed')
   ├─ UPSERT subscriptions (plan: 'premium')
   └─ COMMIT
4. Return 200 OK (<800ms)
        ↓
Frontend: Receive WebSocket event
        ↓
Zustand: set({ isPaywallUnlocked: true })
        ↓
UI: Remove blur overlay instantly
```

**SLA:** Webhook response < 800ms (Frontend UX), full processing < 2s

---

### 3.3. Daily Digest Email

```
Daily 6:00 AM → AI Worker Cron
        ↓
1. Query YouTube Data API (20-30 channels per topic)
2. Filter: viewCount > 100, publishTime < 24h
3. Output: 100-200 candidates
        ↓
4. Whisper API (max 10/video/day/topic)
   - Check Cost Cap before call
   - Skip videos without auto-captions
5. Output: 5-7 high-quality videos
        ↓
6. LLM Extract Hook/Core/Cliffhanger
7. Store in core.content table
        ↓
Daily 7:00 AM → SendGrid Broadcast
        ↓
Email: 3 Snipers per user (same topic)
        ↓
User clicks "Read full" → Magic Link
```

**Daily Cost (per topic):**
- YouTube API: Fixed quota
- Whisper: $0.006 × 10 = $0.06
- LLM: $0.005 × 7 = $0.035
- **Total: ~$0.10/day/topic**

---

## 4. Chi Phí & Tối Ưu

### 4.1. Cost Cap Implementation

**Python Worker:**
```python
class WhisperCostCap:
    MAX_CALLS_PER_DAY = 10
    
    def check_and_increment_cap(self, topic_id: str) -> bool:
        today = date.today()
        current = self.db.get_call_count(topic_id, today)
        
        if current >= self.MAX_CALLS_PER_DAY:
            self.logger.warning(f"Cost cap reached: {topic_id}")
            return False  # Skip this video
        
        self.db.increment_call_count(topic_id, today)
        return True
```

**Database Schema:**
```sql
CREATE TABLE ai_cost_logs (
    id SERIAL PRIMARY KEY,
    topic_id UUID NOT NULL,
    call_date DATE NOT NULL,
    call_count INT DEFAULT 0,
    UNIQUE(topic_id, call_date)
);
```

### 4.2. Lazy Reset Logic

**Backend API:** `POST /api/user/read-count`
- Check `user_states.last_reset_date` vs user's local date
- If different: `UPDATE user_states SET daily_read_count = 0`
- Return `daily_read_count` mới nhất

**Frontend:** Zustand gọi API khi user mở bài viết (không cần cron)

---

## 5. Bảo Mật & Đáng Tin Cậy

### 5.1. JWT Session Security

| Feature | Implementation |
|---------|----------------|
| Token TTL | 7 ngày |
| Refresh | Tự động khi < 24h hết hạn |
| Logout | Invalidate trên server (redis blacklist) |
| 401 Handling | Fetch Wrapper toàn cục |

### 5.2. Stripe Webhook Security

| Feature | Implementation |
|---------|----------------|
| Signature Verification | `Stripe.Signature.verifyHeader()` |
| Idempotency | `webhook_logs.stripe_event_id` UNIQUE INDEX |
| Transaction | `BEGIN/COMMIT/ROLLBACK` cho toàn bộ processing |
| Logging | ALL payloads lưu vào `webhook_logs` |

---

## 6. Mở Rộng Trong Tương Lai

| Phase | Feature | Comment |
|-------|---------|---------|
| **V1.1** | Personalization | Individual content per user (không broadcast) |
| **V1.2** | Comment System | User interaction trên bài viết |
| **V2.0** | Microservices | Tách AI Worker thành service riêng |
| **V2.1** | Real-time | WebSocket cho live session tracking |
| **V3.0** | Scale | PostgreSQL → CockroachDB cho horizontal scaling |

---

## 7. Checklists trước khi Deploy MVP

### 7.1. Frontend
- [ ] Magic Link auto-login < 3s
- [ ] Paywall blur overlay < 800ms mở khóa
- [ ] Zustand state sync sau thanh toán
- [ ] Fetch Wrapper bắt 401 toàn cục
- [ ] Session expired sheet hiển thị đúng

### 7.2. Backend
- [ ] Stripe Webhook idempotency test (duplicate payload)
- [ ] Database transaction test (rollback on error)
- [ ] Whisper Cost Cap test (10/day limit)
- [ ] Lazy reset logic test (timezone edge case)

### 7.3. Database
- [ ] `webhook_logs` partitioning (30-day auto-purge)
- [ ] `user_states` index on (user_id, last_reset_date)
- [ ] `content` full-text search setup

---

**Tài liệu này là source of truth cho MVP "Sniper 60s". Mọi thay đổi phải được discuss với kiến trúc sư.**