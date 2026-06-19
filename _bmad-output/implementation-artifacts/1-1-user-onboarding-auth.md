# Story 1.1: User Onboarding & Magic Link Authentication

**Story ID:** 1-1  
**Epic:** Epic 1 - User Onboarding & Authentication  
**Status:** in-progress  
**Created:** 2026-06-18  
**Baseline Commit:** Initial sprint start  
**Dev Agent Record:**
  - Implementation Plan: Creating Next.js project with TypeScript, implementing Magic Link auth flow, JWT session management, topic subscription system
  - Debug Log: Starting implementation
  - Completion Notes: To be added upon completion  
**File List:**
  - To be populated
**Change Log:**
  - Story created with comprehensive context (2026-06-18)
  - Starting implementation: (2026-06-18)

---

## 1. Story Foundation

### User Story Statement
As a new user who received a Daily Digest email, I want to instantly access the full content by clicking a "Read full" link, so that I can start reading immediately without going through a cumbersome registration process.

### Business Value
- **Free-to-Paid Conversion:** Smooth onboarding is the first touchpoint for conversion. Every friction point reduces conversion rates.
- **First Impression:** The onboarding experience shapes the user's perception of the entire product quality.
- **Content Access:** Users expect instant access to content they paid for (via time/attention) through email subscription.

### Functional Requirements Covered
- **FR-1:** Đăng ký Chủ đề - Cho phép user Free chọn 1 chủ đề. User Premium chọn không giới hạn.
- **FR-3:** Magic Link Auth - Click từ email tự động tạo JWT session. Magic Link token chỉ có TTL đúng 24 giờ.

### Acceptance Criteria (BDD Format)
- **AC-1:** Khi user click Magic Link từ email, hệ thống xác thực token và tạo JWT session.
- **AC-2:** Magic Link token có TTL đúng 24 giờ. Hết 24h, link hết hạn và user phải yêu cầu link mới.
- **AC-3:** JWT session có TTL 7 ngày và tự động làm mới khi < 24h hết hạn.
- **AC-4:** User được tự động redirect đến dashboard sau khi login thành công.
- **AC-5:** Free tier user phải chọn 1 topic trước khi đọc nội dung.
- **AC-6:** Premium tier user có thể truy cập Topic Settings để quản lý nhiều topics.
- **AC-7:** Session hết hạn (sau 7 ngày) thì user thấy Session Expired Sheet và có thể nhập email để nhận link mới.

---

## 2. Developer Context

### Technical Architecture Overview
This story implements the authentication layer of the "Sniper 60s" platform. The architecture follows a modular monolith pattern with clear separation between Core Service (Next.js) and AI Worker (Python).

### Key Technical Constraints
- **Speed-first (MVP):** Onboarding Magic Link < 3s
- **No passwords:** Magic Link only - no traditional username/password flow
- **Cookie-based auth:** JWT stored in HTTP-only cookies for security
- **Timezone-aware reset:** Read count reset theo timezone của user

### Previous Story Intelligence
N/A - This is the first story in Epic 1.

### Git Intelligence
N/A - First story in sprint.

---

## 3. Technical Requirements

### 3.1 Authentication Flow (Magic Link)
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

### 3.2 JWT Session Management
- **Token TTL:** 7 ngày
- **Auto-refresh:** Tự động khi < 24h hết hạn
- **Logout:** Invalidate trên server (redis blacklist)
- **401 Handling:** Fetch Wrapper toàn cục

### 3.3 Session Expired Flow (Updated - Zustand Pattern)
```
User Session Expires / API 401
        ↓
Fetch Wrapper triggers: useUserStore.getState().setSessionExpired()
        ↓
SessionExpiredSheet UI Component (mounted in root layout)
        ↓
User enters email
        ↓
POST /api/auth/magic-link (resend new link)
        ↓
Email sent with new Magic Link
        ↓
Success State: "Vui lòng check email"
        ↓
User clicks "Về trang chủ" button
        ↓
POST /api/auth/logout (clear HTTP-only cookie)
        ↓
Redirect to /
```

### 3.4 Topic Subscription Flow
```
Free Tier User First Login
        ↓
Topic Selection Screen
        ↓
User selects 1 topic
        ↓
POST /api/subscription/create
        ↓
Store subscription in DB
        ↓
Redirect to dashboard
```

### 3.5 Premium Tier Topic Management
```
Premium Tier User Settings Access
        ↓
Topic Settings Page
        ↓
User can add/remove topics (unlimited)
        ↓
POST /api/subscription/update
        ↓
Update subscriptions in DB
        ↓
Redirect back to settings
```

---

## 4. Architecture Compliance

### 4.1 Stack Requirements
| Layer | Technology | Requirement |
|-------|------------|-------------|
| Frontend | Next.js (App Router) | SSR/SSD cho SEO, API Routes cho auth |
| State | Zustand | Lightweight, minimal boilerplate |
| Auth | JWT + HTTP-only Cookies | Secure session management |
| Database | PostgreSQL 16 | ACID compliance, JSONB support |

### 4.2 Database Schema Changes

#### New Tables
```sql
-- Users table
CREATE TABLE core.users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email TEXT NOT NULL UNIQUE,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Magic link tokens table
CREATE TABLE core.magic_links (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES core.users(id),
    token TEXT NOT NULL UNIQUE,
    expires_at TIMESTAMPTZ NOT NULL,
    used_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- JWT sessions table
CREATE TABLE core.sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES core.users(id),
    session_token TEXT NOT NULL,
    expires_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Subscriptions table
CREATE TABLE core.subscriptions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES core.users(id) NOT NULL,
    topic_id UUID REFERENCES core.topics(id) NOT NULL,
    tier TEXT NOT NULL CHECK (tier IN ('free', 'premium')),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(user_id, topic_id)
);
```

#### User States Table (for read count reset)
```sql
-- User states table (lazy reset logic)
CREATE TABLE core.user_states (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES core.users(id) UNIQUE NOT NULL,
    last_reset_date DATE NOT NULL,
    daily_read_count INT DEFAULT 0,
    timezone TEXT DEFAULT 'UTC',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### Analytics Schema (event logs - separate from core)
```sql
-- Analytics schema for event logging
CREATE SCHEMA analytics;

CREATE TABLE analytics.session_events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL,
    event_name TEXT NOT NULL,
    event_data JSONB,
    timestamp TIMESTAMPTZ DEFAULT NOW()
);

-- Auto-purge policy (30-day retention)
CREATE INDEX idx_session_events_timestamp ON analytics.session_events(timestamp);
```

### 4.3 File Structure

```
src/
├── app/
│   ├── login/
│   │   └── [token]/
│   │       ├── page.tsx          # Client page with auto-redirect logic
│   │       └── error.tsx         # Error handling for invalid/expired tokens
│   ├── dashboard/
│   │   └── page.tsx              # Protected route (requires auth)
│   ├── topic/
│   │   ├── select/               # Free tier topic selection
│   │   │   └── page.tsx
│   │   └── settings/             # Premium tier topic management
│   │       └── page.tsx
│   └── layout.tsx
├── components/
│   ├── auth/
│   │   ├── SessionExpiredSheet.tsx
│   │   └── MagicLinkForm.tsx
│   ├── topic/
│   │   ├── TopicSelector.tsx
│   │   └── TopicSettings.tsx
│   └── ui/
│       ├── button.tsx
│       └── input.tsx
├── lib/
│   ├── auth/
│   │   ├── jwt.ts                # JWT generation/verification
│   │   ├── magic-link.ts         # Magic link generation/validation
│   │   └── session.ts            # Session management
│   ├── db/
│   │   ├── schema.ts             # PostgreSQL schema definitions
│   │   └── queries.ts            # Database queries
│   └── api/
│       └── fetch-wrapper.ts      # Global 401 handler
├── services/
│   └── sendgrid.ts               # Email service (for sending magic links)
├── middleware.ts                 # Next.js middleware for auth protection
└── types/
    ├── auth.d.ts
    └── user.d.ts
```

### 4.4 API Routes

#### POST /api/auth/magic-link
**Request:**
```json
{
  "email": "user@example.com"
}
```

**Response (200 OK):**
```json
{
  "message": "Magic link sent to user@example.com"
}
```

**Logic:**
1. Validate email format
2. Find or create user
3. Generate unique token (UUID v4)
4. Set expires_at = NOW() + 24h
5. Store in magic_links table
6. Send email via SendGrid

#### POST /api/auth/verify-magic-link
**Request:**
```json
{
  "token": "uuid-here"
}
```

**Response (200 OK):**
```json
{
  "user": { "id": "...", "email": "..." },
  "token": "jwt-token-here",
  "redirect": "/dashboard"
}
```

**Response (400 Bad Request):**
```json
{
  "error": "Token expired or invalid"
}
```

**Logic:**
1. Find token in magic_links table
2. Check expires_at > NOW()
3. Mark token as used
4. Generate JWT token (expires in 7 days)
5. Store session in sessions table
6. Return JWT + user data

#### POST /api/auth/session/refresh
**Request:** (JWT in cookie)

**Response (200 OK):**
```json
{
  "token": "new-jwt-token",
  "expires_at": "..."
}
```

**Logic:**
1. Verify existing JWT
2. Check if refresh needed (< 24h remaining)
3. Generate new JWT
4. Update sessions table

#### GET /api/auth/session
**Request:** (JWT in cookie)

**Response (200 OK):**
```json
{
  "user": { "id": "...", "email": "..." },
  "isPremium": false,
  "topics": ["tech"],
  "dailyReadCount": 2
}
```

**Logic:**
1. Verify JWT
2. Fetch user data
3. Check subscription status
4. Fetch read count from user_states

#### POST /api/subscription/create
**Request:**
```json
{
  "topic": "tech"
}
```

**Response (200 OK):**
```json
{
  "subscription": { "id": "...", "topic": "tech", "tier": "free" }
}
```

**Logic:**
1. Verify JWT
2. Check if user already has free subscription
3. Create subscription with tier='free'
4. Limit to 1 topic for free tier

#### POST /api/subscription/update
**Request:**
```json
{
  "topics": ["tech", "business", "lifestyle"]
}
```

**Response (200 OK):**
```json
{
  "subscriptions": [
    { "id": "...", "topic": "tech", "tier": "premium" },
    { "id": "...", "topic": "business", "tier": "premium" },
    { "id": "...", "topic": "lifestyle", "tier": "premium" }
  ]
}
```

**Logic:**
1. Verify JWT
2. Check if user is premium
3. Upsert subscriptions for each topic
4. Return all active subscriptions

#### POST /api/user/read-count
**Request:** (JWT in cookie)

**Response (200 OK):**
```json
{
  "dailyReadCount": 2,
  "lastResetDate": "2026-06-18"
}
```

**Logic (Lazy Reset):**
1. Get user's timezone from user_states
2. Compare user's local date with last_reset_date
3. If different: UPDATE user_states SET daily_read_count = 0, last_reset_date = TODAY
4. Return current read count

#### POST /api/auth/logout
**Request:** (JWT in cookie)

**Response (200 OK):**
```json
{
  "message": "Logged out successfully"
}
```

**Logic:**
1. Verify JWT
2. Delete session from sessions table
3. Clear HTTP-only cookie via server response
4. Clear Zustand user state

---

## 5. Library & Framework Requirements

### 5.1 Core Dependencies
| Package | Version | Purpose |
|---------|---------|---------|
| next | ^14.0.0 | App Router, API Routes |
| react | ^18.2.0 | UI framework |
| zustand | ^4.4.0 | State management |
| pg | ^8.11.0 | PostgreSQL client |
| jsonwebtoken | ^9.0.0 | JWT generation/verification |
| crypto | Node.js stdlib | Token generation |
| nodemailer | ^6.9.0 | Email sending (fallback if SendGrid unavailable) |
| @sendgrid/mail | ^8.0.0 | SendGrid integration |

### 5.2 Dev Dependencies
| Package | Version | Purpose |
|---------|---------|---------|
| typescript | ^5.0.0 | Type safety |
| eslint | ^8.0.0 | Code quality |
| prettier | ^3.0.0 | Code formatting |
| vitest | ^1.0.0 | Unit testing |

### 5.3 TypeScript Configuration
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

---

## 6. Testing Requirements

### 6.1 Unit Tests
- `lib/auth/jwt.test.ts` - JWT generation/verification
- `lib/auth/magic-link.test.ts` - Token generation/expires logic
- `lib/auth/session.test.ts` - Session CRUD operations
- `lib/db/queries.test.ts` - Database query logic

### 6.2 Integration Tests
- `app/login/[token]/page.test.tsx` - Magic link redirect flow
- `app/api/auth/magic-link.test.ts` - Magic link API endpoint
- `app/api/auth/verify-magic-link.test.ts` - Verify magic link endpoint
- `app/api/auth/session/refresh.test.ts` - Session refresh endpoint
- `app/topic/select/page.test.tsx` - Topic selection flow

### 6.3 E2E Tests
- User can click magic link and access dashboard
- Expired magic link shows error page
- Session expires after 7 days and shows Sheet
- User can select topic on first login
- Premium user can manage multiple topics

---

## 7. UX Requirements

### 7.1 Magic Link Auto-Login (< 3s SLA)
- **Component:** `app/login/[token]/page.tsx`
- **Flow:** Auto-fetch `/api/auth/verify-magic-link` on mount
- **Loading State:** Spinner + "Đang đăng nhập..."
- **Success:** Auto-redirect to `/dashboard`
- **Error:** Show error message + retry button

### 7.2 Topic Selection Screen
- **Component:** `app/topic/select/page.tsx`
- **Mobile-first Design:** Full-screen, single column
- **Primary Color:** #111111 (Black) - Premium feel
- **CTA:** "Chọn chủ đề của bạn" - large, sticky bottom
- **No Toast:** Silent selection, immediate feedback

### 7.3 Topic Settings (Premium)
- **Component:** `app/topic/settings/page.tsx`
- **Add Topic:** Search + select from list
- **Remove Topic:** Single tap to remove
- **No Limit:** Unlimited topics for premium

### 7.4 Session Expired Sheet
- **Component:** `components/auth/SessionExpiredSheet.tsx`
- **Trigger:** When JWT expires (checked on API 401)
- **Design:** Bottom sheet, slide-up animation (300ms)
- **Form:** Email input + "Gửi link mới" button
- **Trust Signal:** "Hủy bất kỳ lúc nào" link

---

## 8. Success Criteria

### 8.1 Performance Metrics
- Magic Link verification: < 100ms (95th percentile)
- Auto-redirect: < 3s end-to-end
- JWT session refresh: < 50ms
- Read count check: < 20ms

### 8.2 User Experience Metrics
- Onboarding completion rate: > 95%
- Session expiry error rate: < 1%
- Topic selection completion: > 98%

### 8.3 Code Quality
- TypeScript strict mode enabled
- 90%+ test coverage for auth logic
- No console.error in production code
- All API routes have error handling

---

## 9. Acceptance Checklist

- [ ] Magic Link flow works end-to-end
- [ ] Token expires after 24 hours
- [ ] JWT session expires after 7 days
- [ ] Auto-redirect < 3s SLA achieved
- [ ] Topic selection for Free tier (1 topic limit)
- [ ] Topic settings for Premium tier (unlimited)
- [ ] Session expired sheet shows when session expires
- [ ] Read count lazy reset logic implemented
- [ ] Database schema matches architecture
- [ ] API routes follow Next.js patterns
- [ ] Tests pass for all user flows
- [ ] UX matches design requirements
- [ ] Performance SLAs met

---

## 10. Implementation Notes

### 10.1 Security Considerations
- Magic links are single-use (mark as used after verification)
- JWT stored in HTTP-only cookies (not localStorage)
- All auth endpoints protected by Next.js middleware
- Rate limiting on /api/auth/magic-link endpoint

### 10.2 Error Handling
- Token expired → 400 with error message
- Token already used → 400 with error message
- User not found → 404 with error message
- Database error → 500 with generic message (log details)

### 10.3 Edge Cases
- User clicks link after 24h → Show expired message
- User clicks same link twice → Show "already used" message
- User session expires mid-flow → Show Session Expired Sheet
- User timezone changes → Lazy reset handles timezone difference

---

## 11. Tasks and Subtasks

### Task 1: Initialize Next.js Project with TypeScript
- [ ] 1.1 Create Next.js project with App Router
- [ ] 1.2 Configure TypeScript with strict mode
- [ ] 1.3 Set up project structure matching architecture requirements
- [ ] 1.4 Install required dependencies (next, react, zustand, pg, jsonwebtoken, etc.)
- [ ] 1.5 Configure environment variables (.env.local.example)

### Task 2: Set up Database Schema and Connection
- [ ] 2.1 Create PostgreSQL connection module
- [ ] 2.2 Create core schema with users, magic_links, sessions, subscriptions tables
- [ ] 2.3 Create analytics schema for event logging
- [ ] 2.4 Create database migration scripts

### Task 3: Implement JWT Authentication Module
- [ ] 3.1 Create JWT utility functions (generate, verify, refresh)
- [ ] 3.2 Implement session management with Redis support
- [ ] 3.3 Create HTTP-only cookie utilities
- [ ] 3.4 Write unit tests for JWT operations

### Task 4: Implement Magic Link Authentication Flow
- [ ] 4.1 Create magic link token generation and validation
- [ ] 4.2 Implement /api/auth/magic-link endpoint
- [ ] 4.3 Implement /api/auth/verify-magic-link endpoint
- [ ] 4.4 Create Magic Link email template
- [ ] 4.5 Write integration tests for magic link flow

### Task 5: Create Session Management System
- [ ] 5.1 Implement session refresh endpoint
- [ ] 5.2 Create global 401 handler in fetch wrapper
- [ ] 5.3 Implement session expiration detection
- [ ] 5.4 Write tests for session management

### Task 6: Implement Topic Subscription System
- [ ] 6.1 Create Free tier topic selection page
- [ ] 6.2 Create Premium tier topic management page
- [ ] 6.3 Implement subscription CRUD operations
- [ ] 6.4 Write tests for subscription system

### Task 7: Create Auth Protected Routes and Middleware
- [ ] 7.1 Implement Next.js middleware for auth protection
- [ ] 7.2 Create protected dashboard route
- [ ] 7.3 Create Session Expired Sheet UI component
- [ ] 7.4 Write integration tests for protected routes

### Task 8: Complete Implementation and Testing
- [ ] 8.1 Update File List with all new files
- [ ] 8.2 Run full test suite
- [ ] 8.3 Validate all acceptance criteria
- [ ] 8.4 Update story status to "review"

---

## 12. Files to Create/Modify

### New Files (CREATE)
```
src/app/login/[token]/
src/app/topic/select/
src/app/topic/settings/
src/components/auth/
src/lib/auth/
src/types/auth.d.ts
src/types/user.d.ts
```

### Modified Files (UPDATE)
```
src/app/dashboard/page.tsx          # Add auth protection
src/middleware.ts                   # Add auth middleware
src/lib/db/schema.ts                # Add auth tables
src/lib/db/queries.ts               # Add auth queries
```

---

**Status:** in-progress  
**Next:** Dev Story implementation

**Tasks Status:**
- Task 1: [ ] Initializing Next.js Project with TypeScript
- Task 2: [ ] Setting up Database Schema and Connection
- Task 3: [ ] Implementing JWT Authentication Module
- Task 4: [ ] Implementing Magic Link Authentication Flow
- Task 5: [ ] Creating Session Management System
- Task 6: [ ] Implementing Topic Subscription System
- Task 7: [ ] Creating Auth Protected Routes and Middleware
- Task 8: [ ] Completing Implementation and Testing

**Completion Note:** Implementation started - first task: Initialize Next.js project

**Completion Note:** Ultimate context engine analysis completed - comprehensive developer guide created