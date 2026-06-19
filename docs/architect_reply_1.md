
## Phân tích kiến trúc và đề xuất:

### Tổng quan: Kiến trúc "Speed-first, Cost-protected"

Với yêu cầu của bạn, tôi đề xuất **Modular Monolith** thay vì Microservices vì:
1. MVP - cần tốc độ triển khai
2. Cost-optimized - giảm overhead của service mesh
3. Đội ngũ nhỏ - dễ quản lý hơn một hệ thống microservices

---

## Đề xuất Kiến trúc tổng thể

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLIENT LAYER                                   │
│  ┌──────────────────────────────┐  ┌──────────────────────────────────┐    │
│  │     Next.js (SPA)            │  │    Email (Daily Digest)          │    │
│  │  - Mobile-first design       │  │  - Magic Link (no login)         │    │
│  │  - State management (Zustand)│  │  - 3 Snipers/day               │    │
│  │  - Zeigarnik Paywall effect  │  │  - Redirect to Web App         │    │
│  └──────────────────────────────┘  └──────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           API GATEWAY LAYER                                 │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                   Next.js API Routes / Express.js                     │  │
│  │  - Auth (JWT + Magic Link)                                            │  │
│  │  - Stripe Integration (One-tap)                                       │  │
│  │  - Magic Link Token Validation (TTL 24h)                             │  │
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
│  └───────────────────────┘
```

---

## 3 Phân hệ Chi tiết Đề xuất

### 1️⃣ **Technical/Integration Architecture - Stripe Payment Flow**

```
┌─────────────┐
│   Frontend  │
│   Next.js   │
└──────┬──────┘
       │ 1. User clicks "Upgrade"
       │ (Apple Pay / Google Pay)
       ▼
┌─────────────────────────────────────────────────┐
│    Next.js API Route: /api/stripe/checkout     │
│    - Validate user session (JWT)               │
│    - Create Stripe Session (Price: $9/month)   │
│    - Return clientSecret                       │
└─────────────────────────────────────────────────┘
       │
       │ 2. Redirect to Stripe Hosted Checkout
       ▼
┌─────────────────────────────────────────────────┐
│           Stripe Server                         │
│    - Handle Apple/Google Pay UI                │
│    - Process Payment                           │
└─────────────────────────────────────────────────┘
       │
       │ 3. Webhook: payment_intent.succeeded
       ▼
┌─────────────────────────────────────────────────┐
│    Next.js Webhook Endpoint: /api/webhook      │
│    - Verify webhook signature (Stripe)         │
│    - Update user subscription in DB            │
│    - Return 200 OK (Fast response <800ms)      │
└─────────────────────────────────────────────────┘
       │
       │ 4. Frontend: Receive event via WebSocket
       │    (or poll /api/user/status endpoint)
       ▼
┌─────────────────────────────────────────────────┐
│         Frontend Paywall Logic                  │
│    - Remove blur overlay instantly             │
│    - Update UI state (Premium unlocked)        │
│    - User continues reading                    │
└─────────────────────────────────────────────────┘
```

**Key Technical Constraints:**
- **TTL Magic Link:** 24 giờ (lưu `token_expires_at` timestamp)
- **Stripe Webhook:** Phản hồi trong <800ms (chỉ cập nhật DB, không xử lý nặng)
- **Paywall Logic:** Đếm bài đọc trong ngày (`daily_read_count`), reset lúc 00:00 theo timezone của user

---

### 2️⃣ **Data Architecture - Tách biệt Database**

```
┌─────────────────────────────────────────────────────────────────────┐
│                     PostgreSQL Database                             │
├─────────────────────────────────────────────────────────────────────┤
│  ┌──────────────────────┐  ┌─────────────────────────────────────┐  │
│  │   Core Schema        │  │   Event Logging Schema              │  │
│  │   (Transactionally    │  │   (Append-only for analytics)      │  │
│  │    Safe)             │  │                                     │  │
│  │                      │  │                                     │  │
│  │ ┌────────────────┐   │  │ ┌──────────────────────────────┐   │  │
│  │ │ users          │   │  │ │ events                      │   │  │
│  │ │ - id           │   │  │ │ - id                        │   │  │
│  │ │ - email        │   │  │ │ - user_id                   │   │  │
│  │ │ - timezone     │   │  │ │ - event_name                │   │  │
│  │ │ - created_at   │   │  │ │ - timestamp                 │   │  │
│  │ └────────────────┘   │  │ │ - metadata (JSONB)          │   │  │
│  │                      │  │ └──────────────────────────────┘   │  │
│  │ ┌────────────────┐   │  │                                     │  │
│  │ │ subscriptions  │   │  │ ┌──────────────────────────────┐   │  │
│  │ │ - user_id      │   │  │ │ user_states                 │   │  │
│  │ │ - plan         │   │  │ │ - user_id                   │   │  │
│  │ │ - status       │   │  │ │ - daily_read_count          │   │  │
│  │ │ - started_at   │   │  │ │ - last_reset_date           │   │  │
│  │ │ - expires_at   │   │  │ │ - timezone                  │   │  │
│  │ └────────────────┘   │  │ │ - reset_scheduled_at        │   │  │
│  │                      │  │ └──────────────────────────────┘   │  │
│  │ ┌────────────────┐   │  │                                     │  │
│  │ │ user_sessions  │   │  │ ┌──────────────────────────────┐   │  │
│  │ │ - session_id   │   │  │ │ paywall_metrics             │   │  │
│  │ │ - magic_link   │   │  │ │ - id                        │   │  │
│  │ │ - expires_at   │   │  │ │ - event_type                │   │  │
│  │ │ - ip_address   │   │  │ │ - article_id                │   │  │
│  │ └────────────────┘   │  │ │ - timestamp                 │   │  │
│  │                      │  │ └──────────────────────────────┘   │  │
│  │ ┌────────────────┐   │  │                                     │  │
│  │ │ content        │   │  │ ┌──────────────────────────────┐   │  │
│  │ │ - id           │   │  │ │ webhook_logs                │   │  │
│  │ │ - video_id     │   │  │ │ - webhook_id                │   │  │
│  │ │ - hook         │   │  │ │ - status                    │   │  │
│  │ │ - core         │   │  │ │ - processed_at              │   │  │
│  │ │ - cliffhanger  │   │  │ └──────────────────────────────┘   │  │
│  │ │ - created_at   │   │  │                                     │  │
│  │ └────────────────┘   │  └─────────────────────────────────────┘  │
│                          └────────────────────────────────────────────┘
└─────────────────────────────────────────────────────────────────────┘
```

**User State Table (for Daily Reset Logic):**
```sql
CREATE TABLE user_states (
    user_id UUID PRIMARY KEY REFERENCES users(id),
    daily_read_count INT DEFAULT 0,
    last_reset_date DATE,  -- Lưu ngày đã reset gần nhất
    timezone TEXT NOT NULL, -- 'America/New_York', 'Asia/Bangkok'
    reset_scheduled_at TIMESTAMPTZ  -- Thời điểm reset tiếp theo (tính theo local time của user)
);
```

**Event Logging (Append-only, fast writes):**
```sql
CREATE TABLE events (
    id SERIAL PRIMARY KEY,
    user_id UUID,
    event_name VARCHAR(50), -- 'paywall_hit', 'button_click', 'bounce'
    timestamp TIMESTAMPTZ DEFAULT NOW(),
    metadata JSONB  -- Additional data: { article_id, session_duration }
);
```

---

### 3️⃣ **AI Pipeline Architecture - Cost-Optimized Reverse Funnel**

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    AI CURATION WORKER (Python)                           │
│                     (Cron Job: Daily 6:00 AM)                            │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  Tầng 1: YouTube Data API Filter                                        │
│  - Query: 20-30 hạt giống channels cho mỗi Topic                       │
│  - Filter criteria: viewCount > 100, publishTime trong 24h              │
│  - Output: 100-200 video candidates                                    │
│  - Cost: YouTube API (fixed quota)                                      │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  Tầng 2: Whisper Auto-captions Filter (Cost Cap: 10 video/day/topic)   │
│  - Check if video has auto-generated captions                           │
│  - ONLY call Whisper API for videos WITH captions                      │
│  - Cost Counter: Increment mỗi khi gọi Whisper                         │
│  - Stop when counter >= 10 (per topic)                                  │
│  - Drop videos without captions (cost leak prevention)                 │
│  - Output: ~5-10 high-quality videos                                    │
│  - Cost: $0.006 * 10 = $0.06/video/day (max)                           │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  Tầng 3: LLM Extraction (Cost: Limited to 5-7 videos)                  │
│  - Input: Video with Whisper transcript                                 │
│  - Prompt: Extract Hook/Core/Cliffhanger in 60s format                 │
│  - Store results in Database                                            │
│  - Cost: ~$0.005-0.01 per video (GPT-4o-mini)                         │
│  - Total daily cost: ~$0.03-0.07                                         │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  Output: 5-7 "Sniper 60s" articles per Topic                            │
│  - Stored in PostgreSQL content table                                   │
│  - Ready for Daily Digest (7:00 AM broadcast)                          │
└──────────────────────────────────────────────────────────────────────────┘
```

**Cost Cap Implementation (Python pseudo-code):**
```python
# cost_cap_manager.py
from datetime import date

class WhisperCostCap:
    MAX_CALLS_PER_DAY = 10
    
    def check_and_increment_cap(self, topic_id: str) -> bool:
        today = date.today()
        
        # Get current count from database
        current_count = self.db.get_call_count(
            topic_id=topic_id,
            date=today
        )
        
        if current_count >= self.MAX_CALLS_PER_DAY:
            self.logger.warning(f"Cost cap reached for {topic_id}: {current_count}/{self.MAX_CALLS_PER_DAY}")
            return False  # Skip this video
        
        # Increment counter
        self.db.increment_call_count(topic_id, today)
        return True  # Proceed with Whisper API call
```

---

## Câu hỏi cuối trước khi tạo tài liệu kiến trúc:

1. **Webhook Endpoint:** Bạn muốn lưu webhook từ Stripe vào `webhook_logs` table ngay khi nhận, hay chỉ log khi có lỗi? (Tôi đề xuất log tất cả để audit trail).

2. **Reset Timezone Logic:** Với logic reset `daily_read_count` lúc 00:00 theo timezone của user, bạn muốn:
   - Một cron job chạy mỗi giờ, check tất cả users có `reset_scheduled_at` <= hiện tại?
   - Hay reset ngay khi user login/access hệ thống (lazy reset)?

3. **Frontend State Management:** Bạn đã chọn Next.js với React, bạn muốn dùng Zustand hay Redux Toolkit cho state quản lý Paywall và User session?

