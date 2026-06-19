# Kiến Trúc Kỹ Thuật & Tích Hợp - Stripe Webhook, Paywall, Magic Link

**Trạng thái:** FINAL  
**Người thiết kế:** Winston (System Architect)  
**Cập nhật lần cuối:** 2026-06-17

---

## 1. Stripe Webhook Flow (Idempotent + Transaction)

### 1.1. Luồng Hoàn Chỉnh

```
┌──────────────────────────────────────────────────────────────────────────┐
│  STRIPE HOSTED CHECKOUT (Apple/Google Pay UI)                            │
│  User completes payment                                                   │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │ payment_intent.succeeded
                                    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  STRIPE SERVER                                                           │
│  Send webhook to: POST /api/webhook/stripe                               │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  NEXT.JS API ROUTE: /api/webhook/stripe/route.ts                         │
│                                                                          │
│  1. VERIFY SIGNATURE (Critical Security)                                │
│     └─ Stripe.Signature.verifyHeader(payload, sig, secret)              │
│                                                                          │
│  2. PARSE PAYLOAD                                                        │
│     └─ { id: 'evt_123', type: 'payment_intent.succeeded', data }       │
│                                                                          │
│  3. CHECK IDEMPOTENCY (防重複)                                           │
│     ┌─ SELECT status FROM webhook_logs WHERE stripe_event_id = $1      │
│     ├─ IF status = 'processed' → RETURN 200 OK (skip)                  │
│     └─ ELSE → CONTINUE                                                  │
│                                                                          │
│  4. DATABASE TRANSACTION (Atomicity)                                     │
│     ┌─ BEGIN                                                            │
│     │                                                                     │
│     ├─ 4.1 INSERT webhook_logs                                          │
│     │   INSERT INTO webhook_logs (                                      │
│     │     stripe_event_id, event_type, payload, status                 │
│     │   ) VALUES (                                                      │
│     │     $1, $2, $3::jsonb, 'processing'                              │
│     │   )                                                               │
│     │                                                                     │
│     ├─ 4.2 PROCESS PAYMENT                                              │
│     │   ┌─ IF event_type = 'payment_intent.succeeded'                  │
│     │   │    UPSERT INTO subscriptions (                               │
│     │   │      user_id, plan, status, stripe_customer_id               │
│     │   │    ) VALUES (                                                 │
│     │   │      $user_id, 'premium', 'active', $customer_id             │
│     │   │    ) ON CONFLICT (user_id) DO UPDATE SET                     │
│     │   │      plan = EXCLUDED.plan,                                   │
│     │   │      status = EXCLUDED.status,                               │
│     │   │      updated_at = NOW()                                       │
│     │   └─ ELSE IF event_type = 'payment_intent.payment_failed'        │
│     │        UPDATE webhook_logs SET status = 'failed' WHERE ...       │
│     │                                                                     │
│     ├─ 4.3 UPDATE LOG STATUS                                            │
│     │    UPDATE webhook_logs SET status = 'processed'                   │
│     │           WHERE stripe_event_id = $1                              │
│     │                                                                     │
│     └─ COMMIT (hoặc ROLLBACK nếu lỗi bất kỳ)                            │
│                                                                          │
│  5. RETURN HTTP 200 OK (<800ms response time)                            │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │ (Frontend nhận WebSocket event)
                                    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  FRONTEND PAYWALL LOGIC (Zustand)                                        │
│  ┌─ set({ isPaywallUnlocked: true })                                    │
│  └─ Remove blur overlay (Zeigarnik effect)                              │
└──────────────────────────────────────────────────────────────────────────┘
```

### 1.2. PostgreSQL Schema

```sql
-- Webhook logs (idempotency + audit trail)
CREATE TABLE webhook_logs (
    id SERIAL PRIMARY KEY,
    stripe_event_id VARCHAR(255) UNIQUE NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    status VARCHAR(20) DEFAULT 'pending',
    processed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Index cho idempotency check
CREATE UNIQUE INDEX idx_webhook_logs_stripe_event_id ON webhook_logs(stripe_event_id);

-- User subscriptions (one-to-one with users)
CREATE TABLE subscriptions (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    user_id UUID UNIQUE NOT NULL REFERENCES users(id),
    plan VARCHAR(50) NOT NULL,
    status VARCHAR(20) NOT NULL,
    started_at TIMESTAMPTZ DEFAULT NOW(),
    expires_at TIMESTAMPTZ,
    stripe_customer_id VARCHAR(255),
    stripe_subscription_id VARCHAR(255),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Index cho lookup user subscription
CREATE INDEX idx_subscriptions_user_id ON subscriptions(user_id);
```

### 1.3. Node.js Implementation

```typescript
// app/api/webhook/stripe/route.ts
import { NextResponse } from 'next/server';
import { buffer } from 'stream/consumers';
import { Readable } from 'stream';

export async function POST(req: Request) {
  const body = await req.text();
  const sig = req.headers.get('stripe-signature')!;
  const endpointSecret = process.env.STRIPE_WEBHOOK_SECRET!;

  let event;
  try {
    // Step 1: Verify signature
    event = stripe.webhooks.constructEvent(body, sig, endpointSecret);
  } catch (err) {
    console.error(`Webhook signature verification failed: ${err.message}`);
    return NextResponse.json({ error: 'Webhook Error' }, { status: 400 });
  }

  const { id: stripe_event_id, type: event_type, data } = event;

  // Step 2: Database transaction
  try {
    await db.transaction(async (client) => {
      // Step 2.1: Check idempotency
      const existingLog = await client.query(
        'SELECT status FROM webhook_logs WHERE stripe_event_id = $1',
        [stripe_event_id]
      );

      if (existingLog.rows.length > 0 && existingLog.rows[0].status === 'processed') {
        console.log(`Webhook ${stripe_event_id} already processed, skipping...`);
        return; // Early return, no error
      }

      // Step 2.2: Insert webhook log
      await client.query(
        `INSERT INTO webhook_logs (stripe_event_id, event_type, payload, status)
         VALUES ($1, $2, $3::jsonb, 'processing')`,
        [stripe_event_id, event_type, JSON.stringify(data)]
      );

      // Step 2.3: Process payment
      if (event_type === 'payment_intent.succeeded') {
        const { customer, amount } = data.object;
        const user_id = data.object.metadata?.user_id;

        await client.query(
          `INSERT INTO subscriptions (user_id, plan, status, stripe_customer_id)
           VALUES ($1, $2, $3, $4)
           ON CONFLICT (user_id) DO UPDATE SET
             plan = EXCLUDED.plan,
             status = EXCLUDED.status,
             stripe_customer_id = EXCLUDED.stripe_customer_id,
             updated_at = NOW()`,
          [user_id, 'premium', 'active', customer]
        );

        // Trigger WebSocket event for frontend
        io.emit('subscription_updated', { user_id, plan: 'premium' });
      }

      // Step 2.4: Update log status
      await client.query(
        'UPDATE webhook_logs SET status = $1, processed_at = NOW() WHERE stripe_event_id = $2',
        ['processed', stripe_event_id]
      );
    });

    // Step 3: Return 200 OK (<800ms)
    return NextResponse.json({ received: true });
  } catch (error) {
    console.error('Transaction failed:', error);
    // Transaction will be rolled back automatically
    return NextResponse.json({ error: 'Internal Server Error' }, { status: 500 });
  }
}
```

---

## 2. Paywall Logic (Zeigarnik Effect)

### 2.1. Luồng Hoạt Động

```
User reads article 1 (Free)
        ↓
User reads article 2 (Free)
        ↓
User reads article 3 (Free)
        ↓
Frontend: Read count = 3
        ↓
Display: Blur overlay (gradient) over Core Mindmap
        ↓
CTA: "Đọc tiếp giải pháp chỉ với $9/tháng"
        ↓
User clicks "Upgrade"
        ↓
Stripe Payment Flow (xem section 1)
        ↓
Frontend: Receive WebSocket event
        ↓
Zustand: set({ isPaywallUnlocked: true })
        ↓
UI: Remove blur overlay instantly
```

### 2.2. Frontend State Management (Zustand)

```typescript
// store/paywallStore.ts
import { create } from 'zustand';

interface PaywallState {
  // State
  isPaywallUnlocked: boolean;
  blurOverlayVisible: boolean;
  dailyReadCount: number;
  
  // Actions
  incrementReadCount: () => void;
  unlockPaywall: () => void;
  checkReadCount: () => Promise<void>;
}

export const usePaywallStore = create<PaywallState>((set, get) => ({
  isPaywallUnlocked: false,
  blurOverlayVisible: false,
  dailyReadCount: 0,

  incrementReadCount: () => {
    const newCount = get().dailyReadCount + 1;
    set({ dailyReadCount: newCount });
    
    // Check if paywall should show (article 3)
    if (newCount === 3) {
      set({ blurOverlayVisible: true });
    }
  },

  unlockPaywall: () => {
    set({ 
      isPaywallUnlocked: true,
      blurOverlayVisible: false,
    });
  },

  checkReadCount: async () => {
    try {
      const res = await fetch('/api/user/read-count');
      if (res.status === 401) {
        // Trigger global 401 handler (Fetch Wrapper)
        useUserStore.getState().setSessionExpired();
        return;
      }
      
      const data = await res.json();
      set({ 
        dailyReadCount: data.daily_read_count,
        isPaywallUnlocked: data.is_premium,
      });
      
      // Auto-unlock if premium
      if (data.is_premium) {
        set({ blurOverlayVisible: false });
      } else if (data.daily_read_count >= 3) {
        set({ blurOverlayVisible: true });
      }
    } catch (error) {
      console.error('Failed to check read count:', error);
    }
  },
}));
```

### 2.3. Backend API: Read Count Check

```typescript
// app/api/user/read-count/route.ts
import { NextResponse } from 'next/server';
import { verifyJWT } from '@/lib/auth';

export async function POST(req: Request) {
  const { userId, timezone } = await verifyJWT(req);

  try {
    // Lazy reset logic
    const result = await db.query(
      `WITH updated_state AS (
         UPDATE user_states
         SET daily_read_count = CASE 
           WHEN last_reset_date != CURRENT_DATE AT TIME ZONE $1 THEN 0 
           ELSE daily_read_count 
         END,
         last_reset_date = CASE 
           WHEN last_reset_count != CURRENT_DATE AT TIME ZONE $1 THEN CURRENT_DATE AT TIME ZONE $1 
           ELSE last_reset_date 
         END
         WHERE user_id = $2
         RETURNING daily_read_count
       )
       SELECT daily_read_count FROM updated_state`,
      [timezone, userId]
    );

    const user = result.rows[0];
    const isPremium = await db.query(
      'SELECT plan FROM subscriptions WHERE user_id = $1 AND status = $2',
      [userId, 'active']
    );

    return NextResponse.json({
      daily_read_count: user.daily_read_count,
      is_premium: isPremium.rows.length > 0,
    });
  } catch (error) {
    console.error('Read count check failed:', error);
    return NextResponse.json({ error: 'Internal Server Error' }, { status: 500 });
  }
}
```

---

## 3. Magic Link Authentication (TTL 24h)

### 3.1. Luồng Hoạt Động

```
User clicks Magic Link in Email
        ↓
URL: https://app.example.com/login/[token]
        ↓
Next.js: app/login/[token]/page.tsx (Server Component)
        ↓
1. Validate token format (UUIDv4)
2. Query: SELECT * FROM magic_links WHERE token = $1
3. Check TTL: token_created_at + 24h > NOW()
4. If valid: Create JWT session
5. Redirect to /dashboard
```

### 3.2. Database Schema

```sql
CREATE TABLE magic_links (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    token UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    expires_at TIMESTAMPTZ NOT NULL DEFAULT (NOW() + INTERVAL '24 hours'),
    used_at TIMESTAMPTZ,
    ip_address INET
);

-- Index cho lookup
CREATE INDEX idx_magic_links_token ON magic_links(token);
CREATE INDEX idx_magic_links_user_id ON magic_links(user_id);
```

### 3.3. Implementation

```typescript
// app/login/[token]/route.ts
import { NextResponse } from 'next/server';

export async function GET(
  req: Request,
  { params }: { params: { token: string } }
) {
  const token = params.token;

  try {
    // Step 1: Validate token format
    if (!isValidUUID(token)) {
      return NextResponse.json({ error: 'Invalid token format' }, { status: 400 });
    }

    // Step 2: Query magic link
    const result = await db.query(
      `SELECT 
         ml.user_id, 
         ml.expires_at, 
         u.email,
         u.timezone
       FROM magic_links ml
       JOIN users u ON ml.user_id = u.id
       WHERE ml.token = $1`,
      [token]
    );

    if (result.rows.length === 0) {
      return NextResponse.json({ error: 'Token not found' }, { status: 404 });
    }

    const { user_id, expires_at, email, timezone } = result.rows[0];

    // Step 3: Check TTL (24h)
    const expiresAt = new Date(expires_at);
    if (expiresAt < new Date()) {
      return NextResponse.json({ error: 'Token expired' }, { status: 410 });
    }

    // Step 4: Mark as used
    await db.query(
      `UPDATE magic_links 
       SET used_at = NOW() 
       WHERE token = $1`,
      [token]
    );

    // Step 5: Create JWT session (7 days TTL)
    const jwtToken = createJWT({
      userId: user_id,
      email: email,
      timezone: timezone,
      expiresIn: '7d',
    });

    // Step 6: Set cookie + Redirect
    const response = NextResponse.redirect(new URL('/dashboard', req.url));
    response.cookies.set('session', jwtToken, {
      httpOnly: true,
      secure: true,
      maxAge: 7 * 24 * 60 * 60, // 7 days
      sameSite: 'strict',
    });

    return response;
  } catch (error) {
    console.error('Magic link verification failed:', error);
    return NextResponse.json({ error: 'Internal Server Error' }, { status: 500 });
  }
}
```

### 3.4. Frontend: Auto-redirect

```tsx
// app/login/[token]/page.tsx
'use client';

import { useEffect } from 'react';
import { useRouter } from 'next/navigation';

export default function MagicLinkPage({ params }: { params: { token: string } }) {
  const router = useRouter();

  useEffect(() => {
    const verifyToken = async () => {
      try {
        const res = await fetch(`/api/magic-link/${params.token}`, {
          credentials: 'include',
        });

        if (res.ok) {
          router.push('/dashboard');
          router.refresh(); // Trigger server component re-render
        } else {
          router.push('/login?error=invalid_token');
        }
      } catch (error) {
        console.error('Token verification failed:', error);
        router.push('/login?error=server_error');
      }
    };

    verifyToken();
  }, []);

  return (
    <div className="flex items-center justify-center min-h-screen">
      <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600"></div>
      <p className="ml-4 text-gray-600">Đang xác thực...</p>
    </div>
  );
}
```

---

## 4. Fetch Wrapper (Global 401 Handler)

### 4.1. Design Pattern

```typescript
// lib/fetchWrapper.ts
import { useUserStore } from '@/store/userState';

export async function fetchWrapper(url: string, options?: RequestInit) {
  const response = await fetch(url, {
    ...options,
    credentials: 'include', // Include cookies
  });

  // Global 401 handler (Đây là chỗ "tóm" tất cả lỗi 401)
  if (response.status === 401) {
    // Trigger session expired state
    useUserStore.getState().setSessionExpired();
    
    // Optional: Redirect to login
    window.location.href = '/login?error=session_expired';
    
    throw new Error('Session expired');
  }

  // Handle other errors
  if (!response.ok) {
    const errorData = await response.json().catch(() => ({}));
    throw new Error(errorData.error || 'Request failed');
  }

  return response.json();
}

// Usage
await fetchWrapper('/api/user/read-count');
await fetchWrapper('/api/stripe/checkout', { method: 'POST' });
```

### 4.2. Session Expired Sheet (UI)

```tsx
// components/SessionExpiredSheet.tsx
'use client';

import { useEffect, useState } from 'react';
import { useUserStore } from '@/store/userState';

export default function SessionExpiredSheet() {
  const { isSessionExpired, resetSessionExpired } = useUserStore();
  const [email, setEmail] = useState('');

  const handleResendLink = async (e: React.FormEvent) => {
    e.preventDefault();
    
    try {
      await fetch('/api/auth/resend-magic-link', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ email }),
      });
      
      alert('Link mới đã được gửi vào email của bạn!');
      resetSessionExpired();
    } catch (error) {
      console.error('Failed to resend link:', error);
    }
  };

  if (!isSessionExpired) return null;

  return (
    <div className="fixed inset-0 bg-black/50 flex items-center justify-center z-50 backdrop-blur-sm">
      <div className="bg-white rounded-lg p-6 max-w-md mx-4 shadow-2xl">
        <div className="mb-4">
          <h3 className="text-xl font-bold text-gray-900">
            Phiên đăng nhập đã hết hạn
          </h3>
          <p className="text-gray-600 mt-2">
            Vui lòng nhập email để nhận link đọc mới. Link cũ đã hết hạn sau 24 giờ.
          </p>
        </div>

        <form onSubmit={handleResendLink}>
          <input
            type="email"
            placeholder="Nhập email của bạn"
            className="w-full border border-gray-300 rounded px-4 py-2 mb-4 focus:ring-2 focus:ring-blue-500 focus:border-transparent"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
            required
          />
          
          <button
            type="submit"
            className="w-full bg-blue-600 text-white py-2 rounded hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2"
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

## 5. Checklist Trực Triển Khai

### 5.1. Stripe Webhook
- [ ] Webhook endpoint public (Vercel public URL)
- [ ] Stripe signature verification test (dummy payload)
- [ ] Idempotency test (send duplicate webhook 2-3 lần)
- [ ] Database transaction test (rollback nếu lỗi giữa chừng)
- [ ] Log tất cả payloads (thành công, thất bại, lỗi rác)

### 5.2. Paywall
- [ ] Blur overlay gradient đúng vị trí (Core Mindmap)
- [ ] WebSocket event phát ra khi payment succeeded
- [ ] Frontend nhận event và remove overlay < 800ms
- [ ] Read count reset lúc 00:00 theo timezone của user

### 5.3. Magic Link
- [ ] TTL 24h kiểm tra đúng
- [ ] Token một lần sử dụng (used_at timestamp)
- [ ] Redirect tự động sau khi click
- [ ] UI loading state khi verify

### 5.4. Global 401 Handler
- [ ] Fetch Wrapper bắt được tất cả 401 responses
- [ ] Session expired sheet hiển thị đúng
- [ ] Resend magic link API hoạt động

---

**Tài liệu này là chi tiết kỹ thuật cho Dev team triển khai các tính năng: Stripe Webhook, Paywall, Magic Link.**