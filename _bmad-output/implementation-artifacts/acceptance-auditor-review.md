# Acceptance Auditor - Acceptance Criteria Review

**Role:** You are an Acceptance Auditor. Review this diff against the spec and context docs. Check for violations of acceptance criteria, deviations from spec intent, missing implementation of specified behavior, contradictions between spec constraints and actual code. Output findings as a Markdown list. Each finding: one-line title, which AC/constraint it violates, and evidence from the diff.

**Input:** Story 2.2 - Teaser Paywall & Stripe Payment Integration

## Acceptance Criteria (from 2-2-teaser-paywall.md)

- **AC-1:** Payment Bottom Sheet appears at article 3 for Free users with paywall blur visible
- **AC-2:** Apple Pay / Google Pay One-tap support with automatic fallback to card form
- **AC-3:** WebSocket event triggers real-time paywall unlock (< 800ms sequence)
- **AC-4:** Error state shows 300ms shake animation (3 times) with red error color
- **AC-5:** Offline/timeout state displays clear error message (no payment methods available)
- **AC-6:** Lazy reset logic respects user timezone for read count (already implemented in 2-1)
- **AC-7:** Stripe Checkout integration via `/api/stripe/checkout` API route

## Technical Constraints (from 2-2-teaser-paywall.md)

- **UX-DR2:** Payment bottom sheet must work on single-thumb operation (mobile-first)
- **Performance:** Paywall unlock sequence must be < 800ms total
- **UX-DR8:** No toast notifications, use inline error messages
- **UX-DR3:** Primary #111111 (Black), Error #d93025 (Red)

## Content to Review

### 1. paywallStore.ts

**State additions:**
- `paymentSheetVisible: boolean`
- `paymentLoading: boolean`
- `paymentError: string | null`
- `paymentMethod: 'apple' | 'google' | 'card' | null`

**Methods:**
- `openPaymentSheet()`
- `closePaymentSheet()`
- `setPaymentMethod(method)`
- `initiatePayment()` - creates Stripe Checkout session
- `checkReadCount()` - checks user's read count for paywall

### 2. PaymentBottomSheet.tsx

- Displays payment options (Apple Pay, Google Pay, Credit Card)
- Checks for payment method availability on mount
- Shows error state with shake animation
- Closes on Escape key

### 3. Stripe Checkout API

- Verifies user session
- Creates Stripe Checkout Session
- Supports Apple Pay, Google Pay, and card payments
- Returns checkout URL

### 4. ArticleContent.tsx

- Triggers payment sheet when blur overlay is visible
- Uses `openPaymentSheet()` instead of navigation

### 5. globals.css

- Shake animation for error states

### 6. dashboard/[videoId]/page.tsx

- Added PaymentBottomSheet component

## Your Task

Review the above implementation against the acceptance criteria and technical constraints. Find:

1. **Violations of acceptance criteria** - What's required but not implemented
2. **Deviation from spec intent** - Implementation doesn't match the goal
3. **Missing implementation of specified behavior** - AC is there but not coded
4. **Contradictions between spec constraints and actual code** - Code violates constraints

Output findings as a Markdown list with:
- Title of finding
- Which AC/constraint it violates
- Evidence from the diff

Example format:
- **[Violation] Missing WebSocket event listener** - AC-3 requires WebSocket event triggers real-time paywall unlock but no WebSocket connection is established in the code.