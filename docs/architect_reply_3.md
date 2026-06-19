
## Cập nhật Kiến trúc - Final v2

### 1. Lazy Reset Logic - Đã phân tách rõ ràng Client/Server

```
┌─────────────────────────────────────────────────────────────────┐
│                    BACKEND (Next.js API Route)                  │
│  POST /api/user/read-count                                      │
│                                                                 │
│  1. Validate JWT token (auth middleware)                       │
│  2. SELECT daily_read_count, last_reset_date, timezone         │
│     FROM user_states WHERE user_id = $1                        │
│                                                                 │
│  3. Compare user's local date vs last_reset_date               │
│     - Nếu ngày mới: UPDATE daily_read_count = 0                │
│  4. RETURN { daily_read_count, is_session_expired }           │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ (fetch từ frontend)
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    FRONTEND (Zustand Store)                     │
│                                                                 │
│  const checkAndResetReadCount = async () => {                  │
│    const res = await fetch('/api/user/read-count');            │
│    const data = await res.json();                              │
│    set({ dailyReadCount: data.daily_read_count });            │
│    if (data.is_session_expired) {                              │
│      set({ isSessionExpired: true });                          │
│    }                                                           │
│  };                                                             │
└─────────────────────────────────────────────────────────────────┘
```

**File structure đề xuất:**
```
src/
├── app/
│   └── api/
│       └── user/
│           └── read-count/
│               └── route.ts        ← API Route backend
├── store/
│   └── userState.ts                ← Zustand client
└── components/
    └── SessionExpiredSheet.tsx     ← Bottom Sheet UI
```

---

### 2. Stripe Webhook - Idempotency & Correct DB Schema

```
┌─────────────────────────────────────────────────────────────────┐
│  Stripe Webhook Endpoint                                        │
│  POST /api/webhook/stripe                                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  1. Verify signature (Stripe)                                  │
│  2. Parse payload (type, data, id)                             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. Check Idempotency:                                          │
│     SELECT status FROM webhook_logs                             │
│     WHERE stripe_event_id = $1                                  │
│                                                                 │
│     - Nếu status = 'processed' → RETURN 200 OK (bỏ qua)        │
│     - Nếu chưa có → TIẾP TỤC                                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  4. Process based on event type:                               │
│                                                                 │
│  - payment_intent.succeeded:                                   │
│    UPSERT INTO subscriptions (user_id, plan, status)          │
│    VALUES ($1, 'premium', 'active')                            │
│                                                                 │
│  - payment_intent.payment_failed:                             │
│    INSERT INTO webhook_logs (...) VALUES (...,'failed')       │
│                                                                 │
│  - invoice.paid:                                               │
│    INSERT INTO webhook_logs (...) VALUES (...,'invoice_paid') │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  5. INSERT/UPDATE webhook_logs:                                │
│     - stripe_event_id (unique index)                           │
│     - event_type                                               │
│     - payload (JSONB)                                          │
│     - status = 'processed'                                     │
│     - processed_at = NOW()                                     │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
│  RETURN 200 OK                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**DB Schema Updates:**

```sql
-- Webhook logs (idempotency + audit trail)
CREATE TABLE webhook_logs (
    id SERIAL PRIMARY KEY,
    stripe_event_id VARCHAR(255) UNIQUE NOT NULL,  -- Stripe ID
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    status VARCHAR(20) DEFAULT 'pending',          -- pending/processed/failed
    processed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- User subscriptions (one-to-one with users)
CREATE TABLE subscriptions (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    user_id UUID UNIQUE NOT NULL REFERENCES users(id),
    plan VARCHAR(50) NOT NULL,                     -- 'free' | 'premium'
    status VARCHAR(20) NOT NULL,                   -- 'active' | 'cancelled' | 'past_due'
    started_at TIMESTAMPTZ DEFAULT NOW(),
    expires_at TIMESTAMPTZ,
    stripe_customer_id VARCHAR(255),
    stripe_subscription_id VARCHAR(255),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

---

### 3. State Management - Magic Link Session Expired

```typescript
// store/userState.ts
import { create } from 'zustand';

interface UserState {
  // Basic
  user: User | null;
  dailyReadCount: number;
  
  // Paywall
  isPaywallUnlocked: boolean;
  blurOverlayVisible: boolean;
  
  // Session
  isSessionExpired: boolean;  // ← MỚI BỔ SUNG
  sessionExpiresAt: Date | null;
  
  // Actions
  checkReadCount: () => Promise<void>;
  resetSessionExpired: () => void;
  setSessionExpired: () => void;
}

export const useUserStore = create<UserState>((set, get) => ({
  user: null,
  dailyReadCount: 0,
  isPaywallUnlocked: false,
  blurOverlayVisible: false,
  isSessionExpired: false,
  sessionExpiresAt: null,

  checkReadCount: async () => {
    try {
      const res = await fetch('/api/user/read-count');
      if (res.status === 401) {
        set({ isSessionExpired: true });
        return;
      }
      
      const data = await res.json();
      set({ 
        dailyReadCount: data.daily_read_count,
        isPaywallUnlocked: data.is_premium,
      });
    } catch (error) {
      console.error('Failed to check read count:', error);
    }
  },

  setSessionExpired: () => set({ isSessionExpired: true }),
  
  resetSessionExpired: () => set({ isSessionExpired: false }),
}));
```

**UI Component cho Session Expired:**

```tsx
// components/SessionExpiredSheet.tsx
'use client';

import { useEffect } from 'react';
import { useUserStore } from '@/store/userState';

export default function SessionExpiredSheet() {
  const { isSessionExpired, resetSessionExpired } = useUserStore();

  if (!isSessionExpired) return null;

  return (
    <div className="fixed inset-0 bg-black/50 flex items-center justify-center z-50">
      <div className="bg-white rounded-lg p-6 max-w-md mx-4">
        <h3 className="text-xl font-bold mb-2">Phiên đăng nhập đã hết hạn</h3>
        <p className="text-gray-600 mb-4">
          Vui lòng nhập email để nhận link đọc mới. Link cũ đã hết hạn sau 24 giờ.
        </p>
        
        <form onSubmit={handleResendLink}>
          <input
            type="email"
            placeholder="Nhập email của bạn"
            className="w-full border rounded px-4 py-2 mb-4"
            required
          />
          <button
            type="submit"
            className="w-full bg-blue-600 text-white py-2 rounded hover:bg-blue-700"
          >
            Gửi link mới
          </button>
        </form>
      </div>
    </div>
  );
}
```

---

## Tóm tắt các file cần tạo

| File | Mô tả | Priority |
|------|-------|----------|
| `00-overview.md` | Tổng quan kiến trúc hệ thống | High |
| `01-technical-integration.md` | Luồng Stripe, Webhook, Paywall | High |
| `02-data-architecture.md` | Schema Core + Event Logging | High |
| `03-ai-pipeline.md` | Reverse Funnel Curation + Cost Cap | Medium |
| `04-client-server-boundary.md` | **MỚI** Phân tách Client/Server rõ ràng | High |
| `05-session-management.md` | **MỚI** Magic Link TTL + Session Expired | Medium |

