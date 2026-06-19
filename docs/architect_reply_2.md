Cảm ơn bạn **HaiPH** đã phản hồi chi tiết. Tôi đã cập nhật lại kiến trúc dựa trên feedback của bạn:

## Cập nhật Kiến trúc - Phiên bản Final

### 1. Stripe Webhook Flow (Đã cập nhật theo feedback)
```
┌──────────────┐
│  Stripe      │
│  Webhook     │
└──────┬───────┘
       │ payment_intent.succeeded
       ▼
┌────────────────────────────────────────────────────────┐
│  Next.js Webhook: /api/webhook/stripe                  │
│                                                        │
│  1. Verify signature (Stripe)                         │
│  2. INSERT INTO webhook_logs (...) - ALL payloads     │
│  3. UPDATE users SET subscription = 'premium'         │
│  4. Return HTTP 200 OK (<800ms response time)         │
└────────────────────────────────────────────────────────┘
       │
       │ (Frontend nhận event qua WebSocket hoặc polling)
       ▼
┌────────────────────────────────────────────────────────┐
│  Frontend: Paywall Logic                               │
│  1. Nhận signal: subscription changed                 │
│  2. Remove blur overlay (Zeigarnik effect)             │
│  3. Update UI state instantly                          │
└────────────────────────────────────────────────────────┘
```

**Key update:** Webhook logs sẽ lưu TẤT CẢ (thành công, thất bại, lỗi), và có policy tự động purge log cũ hơn 30 ngày.

### 2. Lazy Reset Logic (Đã cập nhật)
```typescript
// userState.ts - Zustand
const checkAndResetDailyRead = async (userId: string) => {
  const userState = await db.query(`
    SELECT daily_read_count, last_reset_date, timezone 
    FROM user_states 
    WHERE user_id = $1`, [userId]
  );

  const now = new Date();
  const userLocalTime = new Intl.DateTimeFormat('en-US', {
    timeZone: userState.timezone,
    timeZoneName: 'short'
  }).formatToParts(now);

  // So sánh last_reset_date với ngày hiện tại theo timezone của user
  if (userLocalTime.date !== userState.last_reset_date) {
    await db.query(`
      UPDATE user_states 
      SET daily_read_count = 0, 
          last_reset_date = $1 
      WHERE user_id = $2`, 
      [userLocalTime.date, userId]
    );
  }

  return userState.daily_read_count;
};
```

**Advantage:** Không cần cron job, chi phí O(1), chỉ tính toán khi user thực sự truy cập.

### 3. State Management
- **Chốt Zustand** cho MVP
- Các state key cần quản lý:
  - `isPaywallUnlocked` (boolean)
  - `dailyReadCount` (number)
  - `userSubscription` ('free' | 'premium')
  - `blurOverlayVisible` (boolean)

