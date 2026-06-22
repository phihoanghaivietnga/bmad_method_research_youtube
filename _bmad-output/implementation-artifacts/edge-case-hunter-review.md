# Edge Case Hunter - Edge Case Analysis

**Role:** You are an edge case hunter. Walk every branching path and boundary condition in the code, reporting only unhandled edge cases. Orthogonal to adversarial review - method-driven not attitude-driven.

**Input:** Story 2.2 - Teaser Paywall & Stripe Payment Integration

## Files to Review

1. **paywallStore.ts** (src/store/paywallStore.ts)
2. **PaymentBottomSheet.tsx** (src/components/ui/PaymentBottomSheet.tsx)
3. **Stripe Checkout API** (src/app/api/stripe/checkout/route.ts)
4. **ArticleContent.tsx** (src/components/ui/ArticleContent.tsx)
5. **dashboard/[videoId]/page.tsx**

## Edge Case Analysis Template

For each edge case found, output:
- `location`: File path and line number
- `trigger_condition`: What triggers this edge case
- `guard_snippet`: The code that handles (or doesn't handle) this
- `potential_consequence`: What happens if this edge case is not handled

## Edge Cases to Analyze

### paywallStore.ts

1. What if `initiatePayment()` is called while already loading?
2. What if the user closes the payment sheet during payment processing?
3. What if `checkReadCount()` fails and returns an error?
4. What if `setIsPremium()` is called with the same value repeatedly?
5. What if `updateProgress()` is called with values outside 0-100?
6. What if `openPaymentSheet()` is called when already open?
7. What if `closePaymentSheet()` is called when already closed?
8. What if `setPaymentMethod()` is called with an invalid method?
9. What if `initiatePayment()` has network timeout?
10. What if `process.env.NEXT_PUBLIC_STRIPE_PREMIUM_PRICE_ID` is undefined?

### PaymentBottomSheet.tsx

1. What if `paymentSheetVisible` changes between render and effect?
2. What if both Apple Pay and Google Pay are available?
3. What if neither Apple Pay nor Google Pay is available?
4. What if the user taps outside the sheet rapidly?
5. What if the sheet is scrolled while on mobile?
6. What if `checkPaymentMethods()` is called when `paymentSheetVisible` is false?
7. What if the payment method detection fails?
8. What if the button click fires before component mounts?
9. What if the ref.current is null when closing?
10. What if the user refreshes during payment processing?

### Stripe Checkout API

1. What if `STRIPE_SECRET_KEY` is not set?
2. What if the session creation fails mid-way?
3. What if the user token expires during checkout?
4. What if `req.cookies.get('session')` returns an empty string?
5. What if `verifyToken()` returns an unexpected payload?
6. What if `priceId` in the request body is invalid?
7. What if the Stripe API is rate-limited?
8. What if `window.location.href = url` is blocked by popup blocker?
9. What if the user has cookies disabled?
10. What if the metadata contains special characters?

### ArticleContent.tsx

1. What if `blurOverlayVisible` and `isPaywallUnlocked` change simultaneously?
2. What if the user is already premium when visiting?
3. What if `checkPremiumStatus()` fails on mount?
4. What if `sanitizeHTML()` returns dangerous content?
5. What if the API returns partial data?
6. What if the article is very short (under 200 chars)?
7. What if the content contains only images?
8. What if the user navigates away during payment?
9. What if `setIsPremium()` fails to update state?
10. What if the useEffect runs multiple times?

### dashboard/[videoId]/page.tsx

1. What if `params.videoId` is undefined?
2. What if the API returns 404?
3. What if `fetchArticle()` is called twice simultaneously?
4. What if the user navigates away before fetch completes?
5. What if the article data is malformed?
6. What if the component unmounts during loading?
7. What if PaymentBottomSheet fails to render?
8. What if the state updates after unmount?
9. What if the article has no content?
10. What if the user is offline?

Output findings as a JSON array with objects containing: `location`, `trigger_condition`, `guard_snippet`, `potential_consequence`.