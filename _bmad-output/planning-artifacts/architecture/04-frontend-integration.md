# Tích Hợp Frontend - Next.js, Zustand, Magic Link, Session Expired

**Trạng thái:** FINAL  
**Người thiết kế:** Winston (System Architect)  
**Cập nhật lần cuối:** 2026-06-17

---

## 1. Tổng Quan Frontend Architecture

### 1.1. Directory Structure

```
src/
├── app/                              # Next.js App Router
│   ├── (auth)/                       # Auth routes
│   │   ├── login/
│   │   │   └── [token]/              # Magic Link verification
│   │   │       ├── page.tsx          # Client-side redirect
│   │   │       └── route.ts          # Server-side verification
│   │   └── layout.tsx
│   │
│   ├── dashboard/                    # Main app routes
│   │   ├── page.tsx                  # Home - Article list
│   │   ├── [videoId]/                # Article detail
│   │   │   └── page.tsx
│   │   └── layout.tsx
│   │
│   ├── api/                          # API Routes (Server Actions)
│   │   ├── user/
│   │   │   └── read-count/
│   │   │       └── route.ts
│   │   └── stripe/
│   │       └── checkout/
│   │           └── route.ts
│   │
│   ├── layout.tsx                    # Root layout
│   └── page.tsx                      # Landing page
│
├── store/                            # Zustand State Management
│   ├── userState.ts                  # User session, subscription
│   ├── paywallStore.ts               # Paywall logic, read count
│   └── authStore.ts                  # Magic link, session state
│
├── components/                       # React Components
│   ├── auth/                         # Auth-related components
│   │   ├── SessionExpiredSheet.tsx
│   │   └── MagicLinkForm.tsx
│   ├── ui/                           # Reusable UI components
│   │   ├── Button.tsx
│   │   ├── Input.tsx
│   │   ├── PaywallBlur.tsx
│   │   └── BottomSheet.tsx
│   │
│   └── articles/                     # Article-related components
│       ├── ArticleCard.tsx
│       ├── ArticleContent.tsx
│       └── PaywallCTA.tsx
│
├── lib/                              # Utilities
│   ├── fetchWrapper.ts               # Global 401 handler
│   ├── auth.ts                       # JWT verification
│   └── timezone.ts                   # Timezone utilities
│
└── types/                            # TypeScript Types
    ├── index.ts
    └── zustand.d.ts
```

### 1.2. State Management Strategy

| State | Location | Scope | Lifetime |
|-------|----------|-------|----------|
| User Session | `authStore` | Global | Session |
| Subscription | `userState` | Global | Persistent |
| Paywall | `paywallStore` | Global | Session |
| UI Modal | Component | Local | Component |

---

## 2. State Management (Zustand)

### 2.1. Auth Store

```typescript
// store/authStore.ts
import { create } from 'zustand';

interface AuthState {
  // State
  isAuthenticating: boolean;
  isAuthenticated: boolean;
  sessionToken: string | null;
  
  // Actions
  setAuthenticating: (value: boolean) => void;
  setToken: (token: string) => void;
  clearSession: () => void;
}

export const useAuthStore = create<AuthState>((set) => ({
  isAuthenticating: true,
  isAuthenticated: false,
  sessionToken: null,

  setAuthenticating: (value) => set({ isAuthenticating: value }),
  setToken: (token) => {
    document.cookie = `session=${token}; path=/; max-age=604800; SameSite=Strict; Secure`;
    set({ isAuthenticated: true, sessionToken: token });
  },
  clearSession: () => {
    document.cookie = 'session=; path=/; max-age=0';
    set({ isAuthenticated: false, sessionToken: null });
  },
}));
```

### 2.2. User State (Global 401 Handler - Updated Zustand Pattern)

```typescript
// store/userState.ts
import { create } from 'zustand';
import { useAuthStore } from './authStore';

interface UserState {
  // State
  user: User | null;
  isSessionExpired: boolean;         // ← MỚI BỔ SUNG
  dailyReadCount: number;
  isPremium: boolean;
  
  // Actions
  setUser: (user: User) => void;
  clearUser: () => void;
  setSessionExpired: () => void;     // ← Global 401 trigger
  resetSessionExpired: () => void;
  checkReadCount: () => Promise<void>;
}

export const useUserStore = create<UserState>((set, get) => ({
  user: null,
  isSessionExpired: false,
  dailyReadCount: 0,
  isPremium: false,

  setUser: (user) => set({ user }),
  clearUser: () => set({ user: null }),
  
  setSessionExpired: () => {
    console.warn('[Global 401 Handler] Session expired detected!');
    
    // Clear auth state
    useAuthStore.getState().clearSession();
    
    // Set expired state
    set({ isSessionExpired: true });
    
    // Optional: redirect to login after delay
    setTimeout(() => {
      window.location.href = '/login?error=session_expired';
    }, 1000);
  },
  
  resetSessionExpired: () => set({ isSessionExpired: false }),
  
  checkReadCount: async () => {
    try {
      const res = await fetch('/api/user/read-count', {
        credentials: 'include',
      });
      
      // Global 401 handler được trigger ở đây!
      if (res.status === 401) {
        get().setSessionExpired();
        return;
      }
      
      const data = await res.json();
      set({
        dailyReadCount: data.daily_read_count,
        isPremium: data.is_premium,
      });
    } catch (error) {
      console.error('Failed to check read count:', error);
    }
  },
}));
```

### 2.3. Paywall Store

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
    
    // Show paywall at article 3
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
      const res = await fetch('/api/user/read-count', {
        credentials: 'include',
      });
      
      if (res.status === 401) {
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

---

## 3. Magic Link Authentication

### 3.1. Server-side Verification

```typescript
// app/login/[token]/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { db } from '@/lib/db';
import { createJWT } from '@/lib/auth';

export async function GET(
  req: NextRequest,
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

    // Step 5: Create JWT session (7 days)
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
      secure: process.env.NODE_ENV === 'production',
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

### 3.2. Client-side Auto-redirect

```tsx
// app/login/[token]/page.tsx
'use client';

import { useEffect } from 'react';
import { useRouter, useSearchParams } from 'next/navigation';

export default function MagicLinkPage({ params }: { params: { token: string } }) {
  const router = useRouter();
  const searchParams = useSearchParams();
  const error = searchParams.get('error');

  useEffect(() => {
    const verifyToken = async () => {
      try {
        const res = await fetch(`/api/magic-link/${params.token}`, {
          credentials: 'include',
        });

        if (res.ok) {
          router.push('/dashboard');
          router.refresh();
        } else if (error === 'session_expired') {
          // Show session expired sheet
          useUserStore.getState().setSessionExpired();
        } else {
          router.push('/login?error=invalid_token');
        }
      } catch (error) {
        console.error('Token verification failed:', error);
        router.push('/login?error=server_error');
      }
    };

    verifyToken();
  }, [params.token]);

  if (error === 'session_expired') {
    return <SessionExpiredSheet />;
  }

  return (
    <div className="flex items-center justify-center min-h-screen bg-gradient-to-br from-blue-50 to-purple-50">
      <div className="text-center">
        <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600 mx-auto mb-4"></div>
        <h2 className="text-xl font-semibold text-gray-900">Đang xác thực...</h2>
        <p className="text-gray-600 mt-2">Vui lòng chờ trong giây lát</p>
      </div>
    </div>
  );
}
```

---

## 4. Global 401 Handler (Fetch Wrapper)

### 4.1. Fetch Wrapper Implementation

```typescript
// lib/fetchWrapper.ts
import { useUserStore } from '@/store/userState';

interface FetchOptions extends RequestInit {
  expectedStatus?: number[];
}

export async function fetchWrapper(url: string, options: FetchOptions = {}) {
  const { expectedStatus = [200], ...fetchOptions } = options;
  
  const response = await fetch(url, {
    ...fetchOptions,
    credentials: 'include', // Include cookies
  });

  // Global 401 handler - đây là chỗ "tóm" tất cả lỗi 401
  if (response.status === 401) {
    console.warn('[Fetch Wrapper] 401 Unauthorized detected');
    
    // Trigger session expired state
    useUserStore.getState().setSessionExpired();
    
    throw new Error('Session expired');
  }

  // Handle other errors
  if (!response.ok && !expectedStatus.includes(response.status)) {
    const errorData = await response.json().catch(() => ({}));
    throw new Error(errorData.error || `Request failed with status ${response.status}`);
  }

  return response.json();
}

// Usage examples
// const user = await fetchWrapper('/api/user/profile');
// await fetchWrapper('/api/stripe/checkout', { method: 'POST' });
```

### 4.2. Session Expired Sheet UI

```tsx
// components/SessionExpiredSheet.tsx
'use client';

import { useState } from 'react';
import { useUserStore } from '@/store/userState';

export default function SessionExpiredSheet() {
  const { isSessionExpired, resetSessionExpired } = useUserStore();
  const [email, setEmail] = useState('');
  const [loading, setLoading] = useState(false);

  const handleResendLink = async (e: React.FormEvent) => {
    e.preventDefault();
    
    if (!email.includes('@')) {
      alert('Vui lòng nhập email hợp lệ');
      return;
    }

    setLoading(true);

    try {
      const res = await fetch('/api/auth/resend-magic-link', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ email }),
      });

      if (res.ok) {
        alert('Link mới đã được gửi vào email của bạn!');
        resetSessionExpired();
        setLoading(false);
      } else {
        const error = await res.json();
        alert(error.error || 'Đã có lỗi xảy ra. Vui lòng thử lại.');
        setLoading(false);
      }
    } catch (error) {
      console.error('Failed to resend link:', error);
      alert('Không thể kết nối đến server. Vui lòng thử lại sau.');
      setLoading(false);
    }
  };

  if (!isSessionExpired) return null;

  return (
    <div className="fixed inset-0 bg-black/60 flex items-center justify-center z-50 backdrop-blur-sm p-4">
      <div className="bg-white rounded-lg shadow-2xl max-w-md w-full mx-auto overflow-hidden">
        {/* Header */}
        <div className="bg-gradient-to-r from-red-500 to-pink-600 p-6 text-center">
          <h3 className="text-2xl font-bold text-white">Phiên đăng nhập đã hết hạn</h3>
          <p className="text-red-100 mt-2">Vui lòng nhập email để nhận link đọc mới</p>
        </div>

        {/* Body */}
        <div className="p-6">
          <form onSubmit={handleResendLink} className="space-y-4">
            <div>
              <label className="block text-sm font-medium text-gray-700 mb-1">
                Email của bạn
              </label>
              <input
                type="email"
                placeholder="example@email.com"
                className="w-full border border-gray-300 rounded-lg px-4 py-2 focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-none transition-all"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                required
              />
            </div>

            <button
              type="submit"
              disabled={loading}
              className="w-full bg-blue-600 text-white py-3 rounded-lg hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 disabled:opacity-50 disabled:cursor-not-allowed transition-all flex items-center justify-center"
            >
              {loading ? (
                <>
                  <div className="animate-spin rounded-full h-5 w-5 border-b-2 border-white mr-2"></div>
                  Đang gửi...
                </>
              ) : (
                'Gửi link mới'
              )}
            </button>
          </form>
          
          <div className="mt-4 text-center">
            <p className="text-sm text-gray-500">
              Bạn có thể đăng nhập lại bằng email đã đăng ký. Link sẽ hết hạn sau 24 giờ.
            </p>
          </div>
        </div>

        {/* Footer */}
        <div className="bg-gray-50 p-4 text-center border-t">
          <button
            onClick={() => {
              resetSessionExpired();
              window.location.href = '/';
            }}
            className="text-blue-600 hover:text-blue-800 text-sm font-medium"
          >
            Quay lại trang chủ
          </button>
        </div>
      </div>
    </div>
  );
}
```

---

## 5. Paywall Components

### 5.1. Paywall Blur Component

```tsx
// components/ui/PaywallBlur.tsx
'use client';

import { useEffect, useRef } from 'react';
import { usePaywallStore } from '@/store/paywallStore';

export default function PaywallBlur() {
  const { blurOverlayVisible, isPaywallUnlocked } = usePaywallStore();
  const contentRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    // Monitor scroll position for lazy content reveal
    const handleScroll = () => {
      if (!contentRef.current) return;
      
      const rect = contentRef.current.getBoundingClientRect();
      // Reveal content when it's 50% visible
      if (rect.top < window.innerHeight * 0.5 && rect.bottom > window.innerHeight * 0.5) {
        // Logic for revealing content
      }
    };

    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);
  }, []);

  if (!blurOverlayVisible || isPaywallUnlocked) return null;

  return (
    <div className="relative group">
      {/* Blurred Content */}
      <div className="blur-md transition-all duration-300">
        <div ref={contentRef}>
          {/* Core Mindmap content here */}
        </div>
      </div>

      {/* Overlay */}
      <div className="absolute inset-0 flex items-center justify-center bg-gradient-to-b from-transparent via-gray-200/80 to-gray-300/90 pointer-events-none">
        <div className="bg-white/95 backdrop-blur-sm p-6 rounded-lg shadow-xl text-center max-w-md mx-4">
          <h3 className="text-xl font-bold text-gray-900 mb-2">
            Muốn đọc tiếp giải pháp?
          </h3>
          <p className="text-gray-600 mb-4">
            Bạn đã đọc 3 bài viết miễn phí trong ngày. Nâng cấp lên Premium chỉ với $9/tháng để đọc không giới hạn!
          </p>
          <button 
            onClick={() => window.location.href = '/upgrade'}
            className="w-full bg-gradient-to-r from-blue-600 to-indigo-600 text-white py-3 rounded-lg hover:from-blue-700 hover:to-indigo-700 transition-all shadow-lg hover:shadow-xl transform hover:-translate-y-0.5"
          >
            Nâng cấp ngay
          </button>
        </div>
      </div>
    </div>
  );
}
```

### 5.2. Paywall Upgrade Page

```tsx
// app/upgrade/page.tsx
'use client';

import { useState } from 'react';
import { usePaywallStore } from '@/store/paywallStore';

export default function UpgradePage() {
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const unlockPaywall = usePaywallStore((s) => s.unlockPaywall);

  const handleUpgrade = async (paymentMethod: 'apple' | 'google' | 'card') => {
    setLoading(true);
    setError(null);

    try {
      const res = await fetch('/api/stripe/checkout', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ 
          priceId: process.env.NEXT_PUBLIC_STRIPE_PREMIUM_PRICE_ID,
          paymentMethod,
        }),
      });

      if (!res.ok) {
        const data = await res.json();
        throw new Error(data.error);
      }

      const { url } = await res.json();
      window.location.href = url; // Redirect to Stripe Hosted Checkout
    } catch (err) {
      setError(err.message);
      setLoading(false);
    }
  };

  return (
    <div className="max-w-2xl mx-auto py-12 px-4">
      <div className="bg-white rounded-2xl shadow-xl overflow-hidden">
        {/* Header */}
        <div className="bg-gradient-to-r from-blue-600 to-indigo-600 p-8 text-center">
          <h1 className="text-4xl font-bold text-white mb-2">
            Nâng cấp lên Premium
          </h1>
          <p className="text-blue-100 text-lg">
            Đọc không giới hạn - $9/tháng
          </p>
        </div>

        {/* Features */}
        <div className="p-8">
          <div className="grid grid-cols-1 md:grid-cols-2 gap-6 mb-8">
            {[
              { icon: '⚡', title: 'Đọc không giới hạn', desc: 'Không giới hạn bài viết mỗi ngày' },
              { icon: '🎯', title: 'Nội dung chọn lọc', desc: 'Chỉ những video chất lượng nhất' },
              { icon: '📧', title: 'Daily Digest', desc: '3 bản tóm tắt mỗi sáng' },
              { icon: '🚀', title: 'Cập nhật sớm', desc: 'Truy cập trước các tính năng mới' },
            ].map((feature, i) => (
              <div key={i} className="flex items-center space-x-3">
                <div className="text-2xl">{feature.icon}</div>
                <div>
                  <h3 className="font-semibold text-gray-900">{feature.title}</h3>
                  <p className="text-sm text-gray-600">{feature.desc}</p>
                </div>
              </div>
            ))}
          </div>

          {/* Payment Methods */}
          <div className="space-y-4">
            <p className="text-center text-gray-600 font-medium mb-4">
              Chọn phương thức thanh toán:
            </p>

            <button
              onClick={() => handleUpgrade('apple')}
              disabled={loading}
              className="w-full flex items-center justify-center space-x-3 bg-black text-white py-4 rounded-lg hover:bg-gray-900 transition-all disabled:opacity-50"
            >
              <svg className="w-6 h-6" viewBox="0 0 24 24" fill="currentColor">
                <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8zm-1-13h-2v2h2v-2zm0 4h-2v6h2v-6z"/>
              </svg>
              <span>Apple Pay</span>
            </button>

            <button
              onClick={() => handleUpgrade('google')}
              disabled={loading}
              className="w-full flex items-center justify-center space-x-3 bg-white border border-gray-300 text-gray-900 py-4 rounded-lg hover:bg-gray-50 transition-all disabled:opacity-50"
            >
              <svg className="w-6 h-6" viewBox="0 0 24 24" fill="currentColor">
                <path d="M12.545,10.239v3.821h5.445c-0.712,2.315-2.647,3.972-5.445,3.972c-3.332,0-6.033-2.701-6.033-6.032s2.701-6.032,6.033-6.032c1.498,0,2.866,0.549,3.921,1.453l2.814-2.814C17.503,2.988,15.139,2,12.545,2C7.021,2,2.543,6.477,2.543,12s4.478,10,10.002,10c8.396,0,10.249-7.85,9.426-11.748L12.545,10.239z"/>
              </svg>
              <span>Google Pay</span>
            </button>

            <button
              onClick={() => handleUpgrade('card')}
              disabled={loading}
              className="w-full flex items-center justify-center space-x-3 bg-blue-600 text-white py-4 rounded-lg hover:bg-blue-700 transition-all disabled:opacity-50"
            >
              <svg className="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M3 10h18M7 15h1m4 0h1m-7 4h12a3 3 0 003-3V8a3 3 0 00-3-3H6a3 3 0 00-3 3v8a3 3 0 003 3z" />
              </svg>
              <span>Thẻ tín dụng</span>
            </button>
          </div>

          {error && (
            <div className="mt-4 p-3 bg-red-50 text-red-600 rounded-lg text-sm">
              {error}
            </div>
          )}

          <p className="mt-6 text-center text-sm text-gray-500">
            Thanh toán an toàn qua Stripe. Hủy bất kỳ lúc nào.
          </p>
        </div>
      </div>
    </div>
  );
}
```

---

## 6. API Routes (Server Actions)

### 6.1. Read Count Check

```typescript
// app/api/user/read-count/route.ts
import { NextResponse } from 'next/server';
import { verifyJWT } from '@/lib/auth';
import { db } from '@/lib/db';

export async function POST(req: Request) {
  try {
    // Verify JWT and get user info
    const { userId, timezone } = await verifyJWT(req);

    // Lazy reset logic - check if new day
    const result = await db.query(
      `WITH updated_state AS (
         UPDATE user_states
         SET daily_read_count = CASE 
           WHEN last_reset_date != CURRENT_DATE AT TIME ZONE $1 THEN 0 
           ELSE daily_read_count 
         END,
         last_reset_date = CASE 
           WHEN last_reset_date != CURRENT_DATE AT TIME ZONE $1 THEN CURRENT_DATE AT TIME ZONE $1 
           ELSE last_reset_date 
         END
         WHERE user_id = $2
         RETURNING daily_read_count
       )
       SELECT daily_read_count FROM updated_state`,
      [timezone, userId]
    );

    // Check premium status
    const premiumResult = await db.query(
      'SELECT plan FROM subscriptions WHERE user_id = $1 AND status = $2',
      [userId, 'active']
    );

    return NextResponse.json({
      daily_read_count: result.rows[0].daily_read_count,
      is_premium: premiumResult.rows.length > 0,
    });
  } catch (error) {
    console.error('Read count check failed:', error);
    return NextResponse.json({ error: 'Internal Server Error' }, { status: 500 });
  }
}
```

### 6.2. Stripe Checkout

```typescript
// app/api/stripe/checkout/route.ts
import { NextResponse } from 'next/server';
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2024-06-20',
});

export async function POST(req: Request) {
  try {
    const { userId, email } = await verifyJWT(req);
    const { priceId, paymentMethod } = await req.json();

    // Create Stripe Checkout Session
    const session = await stripe.checkout.sessions.create({
      payment_method_types: paymentMethod === 'card' ? ['card'] : [],
      line_items: [
        {
          price: priceId,
          quantity: 1,
        },
      ],
      mode: 'subscription',
      success_url: `${process.env.NEXT_PUBLIC_APP_URL}/dashboard?success=true`,
      cancel_url: `${process.env.NEXT_PUBLIC_APP_URL}/upgrade?cancelled=true`,
      metadata: {
        user_id: userId,
        email: email,
      },
      customer_email: email,
      allow_promotion_codes: true,
    });

    return NextResponse.json({ url: session.url });
  } catch (error) {
    console.error('Stripe checkout failed:', error);
    return NextResponse.json({ error: 'Internal Server Error' }, { status: 500 });
  }
}
```

---

## 7. Checklist Deploy

### 7.1. Frontend
- [ ] Zustand stores initialized
- [ ] Fetch Wrapper 401 handler hoạt động
- [ ] Session expired sheet hiển thị đúng
- [ ] Magic Link auto-login < 3s
- [ ] Paywall blur overlay < 800ms

### 7.2. API Routes
- [ ] `/api/user/read-count` trả về đúng `daily_read_count`
- [ ] `/api/stripe/checkout` redirect đúng Stripe URL
- [ ] JWT verification cho所有 endpoints

### 7.3. Build
- [ ] Production build successful
- [ ] Environment variables configured
- [ ] SSL/HTTPS enabled

---

**Tài liệu này là chi tiết kỹ thuật cho Frontend integration. Mọi thay đổi Zustand store phải qua review kiến trúc sư.**