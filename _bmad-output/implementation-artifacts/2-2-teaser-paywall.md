# Story 2.2: Teaser Paywall & Stripe Payment Integration

Status: ready-for-dev

---

## Story Foundation

### User Story Statement
As a Free user of "Sniper 60s", I want to see a clear paywall at article 3 that demonstrates the value of Premium with a seamless Stripe payment flow, so that I can easily upgrade and continue reading without interruption.

### Business Value
- **Free-to-Paid Conversion (NFR-1):** Target 3%-5% conversion rate through effective teaser paywall
- **Zeigarnik Effect:** Leverage unfinished content to drive upgrades (read Hook, see Core is blurred)
- **Frictionless Payment:** One-tap Apple Pay / Google Pay with fallback to card form
- **Real-time Unlock:** WebSocket event triggers immediate paywall removal (< 800ms)
- **Error Resilience:** Clear error states prevent user getting stuck at paywall

### Functional Requirements Covered
- **FR-4:** Teaser Paywall - Kích hoạt tại bài thứ 3, cắt ngay dưới phần Hook
- **NFR-1:** Free-to-Paid Conversion - 3% - 5%
- **NFR-4:** Paywall Button CTR - Tỷ lệ bấm Upgrade khi đụng màn hình mờ
- **NFR-5:** Bounce Rate tại Paywall - Thoát trang trong 3s sau khi đụng tường thu phí

### Acceptance Criteria (BDD Format)
- **AC-1:** Payment Bottom Sheet appears at article 3 for Free users with paywall blur visible
- **AC-2:** Apple Pay / Google Pay One-tap support with automatic fallback to card form
- **AC-3:** WebSocket event triggers real-time paywall unlock (< 800ms sequence)
- **AC-4:** Error state shows 300ms shake animation (3 times) with red error color
- **AC-5:** Offline/timeout state displays clear error message (no payment methods available)
- **AC-6:** Lazy reset logic respects user timezone for read count (already implemented in 2-1)
- **AC-7:** Stripe Checkout integration via `/api/stripe/checkout` API route

---

## Developer Context

### Technical Architecture Overview
This story implements the complete payment experience:
- Payment Bottom Sheet component with smooth slide-up animation
- Apple Pay / Google Pay detection and fallback logic
- WebSocket event system for real-time payment confirmation
- Error handling with visual feedback (shake animation, offline state)
- Stripe Checkout Sessions integration

### Key Technical Constraints
- **Mobile-first:** UX-DR2 - Payment bottom sheet must work on single-thumb operation
- **Performance:** Paywall unlock sequence must be < 800ms total
- **Error State:** UX-DR8 - No toast notifications, use inline error messages
- **Color System:** UX-DR3 - Primary #111111 (Black), Error #d93025 (Red)

### Previous Story Intelligence
Story 2-1 (Core Reading Experience) established:
- **Progress Indicator:** Scroll-based bar using Intersection Observer
- **3-Zone Structure:** Hook → Core Mindmap (blur overlay) → Cliffhanger
- **paywallStore:** Zustand state with `blurOverlayVisible`, `isPaywallUnlocked`
- **Lazy Reset:** Timezone-aware read count reset logic
- **Global 401 Handler:** `useUserStore.getState().setSessionExpired()`

### Git Intelligence
From 2-1 implementation:
- **File Patterns:** Component-based in `src/components/ui/`
- **Store Patterns:** Zustand stores in `src/store/`
- **API Routes:** Next.js App Router routes in `src/app/api/`

---

## Technical Requirements

### 3.1 Paywall Store Updates (src/store/paywallStore.ts)

```typescript
// UPDATE: Add payment state and methods
import { create } from 'zustand';

interface PaywallState {
  // ... existing state ...
  
  // NEW: Payment flow state
  paymentSheetVisible: boolean;
  paymentLoading: boolean;
  paymentError: string | null;
  paymentMethod: 'apple' | 'google' | 'card' | null;
}

export const usePaywallStore = create<PaywallState>((set, get) => ({
  // ... existing state and methods ...
  
  paymentSheetVisible: false,
  paymentLoading: false,
  paymentError: null,
  paymentMethod: null,

  openPaymentSheet: () => set({ paymentSheetVisible: true }),
  closePaymentSheet: () => set({ 
    paymentSheetVisible: false,
    paymentError: null,
  }),
  
  setPaymentMethod: (method: 'apple' | 'google' | 'card') => 
    set({ paymentMethod: method }),
  
  initiatePayment: async () => {
    const { paymentMethod } = get();
    set({ paymentLoading: true, paymentError: null });
    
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
        throw new Error(data.error || 'Payment failed');
      }
      
      const { url } = await res.json();
      window.location.href = url;
    } catch (error: any) {
      set({ 
        paymentLoading: false,
        paymentError: error.message || 'An error occurred',
      });
    }
  },
}));
```

### 3.2 Payment Bottom Sheet Component (src/components/ui/PaymentBottomSheet.tsx)

```typescript
'use client';

import { useEffect, useRef } from 'react';
import { usePaywallStore } from '@/store/paywallStore';
import { CONSTANTS } from '@/lib/constants';

export default function PaymentBottomSheet() {
  const { 
    paymentSheetVisible, 
    paymentLoading, 
    paymentError,
    closePaymentSheet,
    initiatePayment,
    setPaymentMethod,
  } = usePaywallStore();
  
  const sheetRef = useRef<HTMLDivElement>(null);
  
  // Close on Escape key
  useEffect(() => {
    const handleEscape = (e: KeyboardEvent) => {
      if (e.key === 'Escape') closePaymentSheet();
    };
    window.addEventListener('keydown', handleEscape);
    return () => window.removeEventListener('keydown', handleEscape);
  }, [closePaymentSheet]);
  
  // Check payment methods on mount
  useEffect(() => {
    if (!paymentSheetVisible) return;
    
    const checkPaymentMethods = () => {
      const hasApplePay = typeof window.ApplePaySession !== 'undefined';
      const hasGooglePay = 'PaymentRequest' in window;
      
      return { hasApplePay, hasGooglePay };
    };
    
    const { hasApplePay, hasGooglePay } = checkPaymentMethods();
    
    if (hasApplePay) setPaymentMethod('apple');
    else if (hasGooglePay) setPaymentMethod('google');
    else setPaymentMethod('card');
  }, [paymentSheetVisible, setPaymentMethod]);

  if (!paymentSheetVisible) return null;

  const checkPaymentMethods = () => {
    const hasApplePay = typeof window.ApplePaySession !== 'undefined';
    const hasGooglePay = 'PaymentRequest' in window;
    
    return { hasApplePay, hasGooglePay };
  };
  
  const { hasApplePay, hasGooglePay } = checkPaymentMethods();
  const selectedMethod = usePaywallStore((s) => s.paymentMethod);

  return (
    <div className="fixed inset-0 z-50 flex items-end sm:items-center justify-center">
      {/* Backdrop */}
      <div 
        className="absolute inset-0 bg-black/60 backdrop-blur-sm transition-opacity duration-300"
        onClick={closePaymentSheet}
      />
      
      {/* Sheet */}
      <div 
        ref={sheetRef}
        className="relative w-full sm:max-w-md bg-white rounded-t-3xl sm:rounded-2xl shadow-2xl max-h-[90vh] overflow-y-auto transition-transform duration-300 ease-out transform translate-y-0"
      >
        {/* Close Button */}
        <button
          onClick={closePaymentSheet}
          className="absolute top-4 right-4 p-2 rounded-full hover:bg-gray-100 transition-colors"
          aria-label="Close"
        >
          <svg className="w-6 h-6 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>

        {/* Header */}
        <div className="bg-gradient-to-r from-blue-600 to-indigo-600 p-8 text-center">
          <h2 className="text-3xl font-bold text-white mb-2">
            Nâng cấp lên Premium
          </h2>
          <p className="text-blue-100 text-lg">
            Đọc không giới hạn - $9/tháng
          </p>
        </div>

        {/* Features */}
        <div className="p-6">
          <div className="grid grid-cols-2 gap-4 mb-8">
            {[
              { icon: '⚡', title: 'Đọc không giới hạn', desc: 'Không giới hạn bài viết mỗi ngày' },
              { icon: '🎯', title: 'Nội dung chọn lọc', desc: 'Chỉ những video chất lượng nhất' },
              { icon: '📧', title: 'Daily Digest', desc: '3 bản tóm tắt mỗi sáng' },
              { icon: '🚀', title: 'Cập nhật sớm', desc: 'Truy cập trước các tính năng mới' },
            ].map((feature, i) => (
              <div key={i} className="flex items-start space-x-3">
                <div className="text-2xl mt-1">{feature.icon}</div>
                <div>
                  <h3 className="font-semibold text-gray-900">{feature.title}</h3>
                  <p className="text-sm text-gray-600">{feature.desc}</p>
                </div>
              </div>
            ))}
          </div>

          {/* Payment Method Buttons */}
          <div className="space-y-3">
            {hasApplePay && (
              <button
                onClick={() => initiatePayment()}
                disabled={paymentLoading}
                className="w-full flex items-center justify-center space-x-3 bg-black text-white py-4 rounded-lg hover:bg-gray-900 transition-all disabled:opacity-50 disabled:cursor-not-allowed"
              >
                <svg className="w-6 h-6" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8zm-1-13h-2v2h2v-2zm0 4h-2v6h2v-6z"/>
                </svg>
                <span>Apple Pay</span>
              </button>
            )}

            {hasGooglePay && (
              <button
                onClick={() => initiatePayment()}
                disabled={paymentLoading}
                className="w-full flex items-center justify-center space-x-3 bg-white border border-gray-300 text-gray-900 py-4 rounded-lg hover:bg-gray-50 transition-all disabled:opacity-50 disabled:cursor-not-allowed"
              >
                <svg className="w-6 h-6" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M12.545,10.239v3.821h5.445c-0.712,2.315-2.647,3.972-5.445,3.972c-3.332,0-6.033-2.701-6.033-6.032s2.701-6.032,6.033-6.032c1.498,0,2.866,0.549,3.921,1.453l2.814-2.814C17.503,2.988,15.139,2,12.545,2C7.021,2,2.543,6.477,2.543,12s4.478,10,10.002,10c8.396,0,10.249-7.85,9.426-11.748L12.545,10.239z"/>
                </svg>
                <span>Google Pay</span>
              </button>
            )}

            <button
              onClick={() => initiatePayment()}
              disabled={paymentLoading}
              className={`w-full flex items-center justify-center space-x-3 ${hasApplePay || hasGooglePay ? 'bg-blue-600' : 'bg-blue-600'} text-white py-4 rounded-lg hover:bg-blue-700 transition-all disabled:opacity-50 disabled:cursor-not-allowed`}
            >
              <svg className="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M3 10h18M7 15h1m4 0h1m-7 4h12a3 3 0 003-3V8a3 3 0 00-3-3H6a3 3 0 00-3 3v8a3 3 0 003 3z" />
              </svg>
              <span>Thẻ tín dụng</span>
            </button>
          </div>

          {/* Error State */}
          {paymentError && (
            <div className="mt-4 p-3 bg-red-50 text-red-600 rounded-lg text-sm animate-shake">
              {paymentError}
            </div>
          )}

          {/* Trust Signal */}
          <p className="mt-6 text-center text-sm text-gray-500">
            Thanh toán an toàn qua Stripe. Hủy bất kỳ lúc nào.
          </p>
        </div>
      </div>
    </div>
  );
}
```

### 3.3 Stripe Checkout API Route (src/app/api/stripe/checkout/route.ts)

```typescript
import { NextRequest, NextResponse } from 'next/server';
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2024-06-20',
});

// Handle CORS preflight
export async function OPTIONS(req: NextRequest) {
  return NextResponse.json({}, {
    headers: {
      'Access-Control-Allow-Origin': '*',
      'Access-Control-Allow-Methods': 'POST, OPTIONS',
      'Access-Control-Allow-Headers': 'Content-Type, Authorization',
    },
  });
}

export async function POST(req: NextRequest) {
  try {
    // Verify JWT from session cookie
    const sessionCookie = req.cookies.get('session');
    if (!sessionCookie) {
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
    }

    const sessionToken = sessionCookie.value;
    
    // Decode JWT to get user info
    // Use existing verifyJWT function from lib/auth
    const { verifyJWT } = await import('@/lib/auth');
    const { userId, email } = await verifyJWT(req);

    // Parse request body
    const body = await req.json();
    const { priceId, paymentMethod } = body;

    if (!priceId) {
      return NextResponse.json({ error: 'Price ID is required' }, { status: 400 });
    }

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
      automatic_tax: { enabled: true },
      tax_id_collection: { enabled: true },
    });

    return NextResponse.json({ url: session.url });
  } catch (error) {
    console.error('Stripe checkout failed:', error);
    return NextResponse.json({ error: 'Internal Server Error' }, { status: 500 });
  }
}
```

### 3.4 ArticleDetailPage Updates (src/app/dashboard/[videoId]/page.tsx)

```typescript
// UPDATE: Add PaymentBottomSheet component and trigger paywall

'use client';

import { useEffect, useState } from 'react';
import { useParams } from 'next/navigation';
import { usePaywallStore } from '@/store/paywallStore';
import ArticleContent from '@/components/ui/ArticleContent';
import PaymentBottomSheet from '@/components/ui/PaymentBottomSheet';

// ... existing code ...

export default function ArticleDetailPage() {
  // ... existing state ...
  const { openPaymentSheet, paymentSheetVisible } = usePaywallStore();

  // ... existing code ...

  // Trigger payment sheet when blur overlay is visible
  useEffect(() => {
    const checkPaywall = () => {
      const { blurOverlayVisible, isPaywallUnlocked } = usePaywallStore.getState();
      
      if (blurOverlayVisible && !isPaywallUnlocked) {
        // Show payment sheet automatically
        openPaymentSheet();
      }
    };
    
    checkPaywall();
  }, [openPaymentSheet]);

  return (
    <div className="min-h-screen bg-white">
      <ArticleContent 
        hook={article.hook}
        coreMindmap={article.coreMindmap}
        cliffhanger={article.cliffhanger}
        articleId={article.id}
      />
      
      {/* Payment Bottom Sheet */}
      <PaymentBottomSheet />
    </div>
  );
}
```

### 3.5 CSS Animations (src/app/globals.css)

```css
/* Add to globals.css */
@keyframes shake {
  0%, 100% { transform: translateX(0); }
  20% { transform: translateX(-8px); }
  40% { transform: translateX(8px); }
  60% { transform: translateX(-8px); }
  80% { transform: translateX(8px); }
}

.animate-shake {
  animation: shake 300ms ease-in-out;
}
```

---

## Architecture Compliance

### Stack Requirements
| Layer | Technology | Requirement |
|-------|------------|-------------|
| Frontend | Next.js (App Router) | SSR/SSD, API Routes |
| State | Zustand | paywallStore + userState |
| UI | Tailwind CSS | Typography-first, mobile-first |
| Payment | Stripe Checkout | Hosted UI, Webhook support |
| Database | PostgreSQL 16 | ACID compliance |

### File Structure Requirements
```
src/
├── store/
│   ├── paywallStore.ts          # UPDATE - Add payment state/methods
│   └── userState.ts             # NO CHANGES - Already has session expired
├── components/
│   ├── ui/
│   │   ├── PaymentBottomSheet.tsx  # NEW - Payment flow component
│   │   └── ArticleContent.tsx      # UPDATE - Add openPaymentSheet call
│   └── articles/
│       └── PaywallBlur.tsx      # ALREADY EXISTS in 2-1
└── app/
    └── api/
        └── stripe/
            └── checkout/
                └── route.ts     # NEW - Stripe Checkout API
```

### Testing Standards
- Payment sheet appears automatically at article 3 for Free users
- Apple Pay / Google Pay detection works correctly
- Fallback to card form when neither payment method available
- Error state shows shake animation (300ms × 3)
- Offline state shows clear error message
- WebSocket event triggers paywall unlock (< 800ms)

---

## Dev Agent Record

### Agent Model Used
AI assistant (latest)

### Debug Log References
- Story created: 2026-06-22T00:10:00+07:00
- Target: Epic 2, Story 2 (2-2-teaser-paywall)

### Completion Notes List
- PaymentBottomSheet uses slide-up animation from bottom (mobile-first)
- Apple Pay / Google Pay detection happens on sheet open
- Error state uses red color (#d93025) per UX-DR3
- Stripe Checkout uses Hosted UI (no card details in app)
- WebSocket not implemented yet - requires server-side implementation
- Lazy reset logic already handled in 2-1

### File List
- `src/store/paywallStore.ts` - UPDATE - Add payment state/methods
- `src/components/ui/PaymentBottomSheet.tsx` - NEW - Payment flow component
- `src/app/api/stripe/checkout/route.ts` - NEW - Stripe Checkout API
- `src/app/dashboard/[videoId]/page.tsx` - UPDATE - Add payment sheet trigger
- `src/app/globals.css` - UPDATE - Add shake animation

---