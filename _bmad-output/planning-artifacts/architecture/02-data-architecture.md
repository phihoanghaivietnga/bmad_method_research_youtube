# Kiến Trúc Dữ Liệu - PostgreSQL Database Schema

**Trạng thái:** FINAL  
**Người thiết kế:** Winston (System Architect)  
**Cập nhật lần cuối:** 2026-06-17

---

## 1. Tổng Quan

### 1.1. Cấu Trúc Database

```
PostgreSQL Database: sniper60s_db
├── Schema: core (Transaction-safe)
│   ├── Tables: users, subscriptions, content, webhook_logs, magic_links, user_states
│   └── Purpose: Giao dịch tài chính, user management, content storage
│
└── Schema: analytics (Append-only)
    ├── Tables: paywall_hits, button_ctr, bounce_rate, session_time
    └── Purpose: Event logging cho analytics, không ảnh hưởng Core DB
```

### 1.2. Lý Do Tách Schema

| Yêu cầu | Giải pháp |
|---------|-----------|
| **Data Integrity** | Core schema dùng transactions, ACID compliance |
| **Performance** | Analytics writes không lock Core DB |
| **Cost Optimization** | Single database, giảm chi phí |
| **Scale Future** | Dễ tách analytics sang data warehouse sau |

---

## 2. Core Schema

### 2.1. users

```sql
-- User accounts
CREATE TABLE users (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    timezone TEXT NOT NULL DEFAULT 'UTC',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Index
CREATE UNIQUE INDEX idx_users_email ON users(email);
```

### 2.2. subscriptions

```sql
-- User subscription status
CREATE TABLE subscriptions (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    user_id UUID UNIQUE NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    plan VARCHAR(50) NOT NULL DEFAULT 'free',
    status VARCHAR(20) NOT NULL DEFAULT 'active',
    started_at TIMESTAMPTZ DEFAULT NOW(),
    expires_at TIMESTAMPTZ,
    stripe_customer_id VARCHAR(255),
    stripe_subscription_id VARCHAR(255),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Index
CREATE INDEX idx_subscriptions_user_id ON subscriptions(user_id);
CREATE INDEX idx_subscriptions_status ON subscriptions(status);
```

### 2.3. content

```sql
-- Sniper 60s articles
CREATE TABLE content (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    video_id VARCHAR(50) UNIQUE NOT NULL,
    title VARCHAR(500) NOT NULL,
    thumbnail_url TEXT,
    channel_name VARCHAR(255),
    hook TEXT NOT NULL,          -- Hook (first 60s summary)
    core JSONB NOT NULL,         -- Core mindmap (structured)
    cliffhanger TEXT NOT NULL,   -- Cliffhanger for next video
    topic VARCHAR(100) NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    published_at TIMESTAMPTZ
);

-- Full-text search index
CREATE INDEX idx_content_search ON content USING GIN (to_tsvector('vietnamese', title || ' ' || hook));
CREATE INDEX idx_content_topic ON content(topic);
CREATE INDEX idx_content_published_at ON content(published_at DESC);
```

### 2.4. webhook_logs

```sql
-- Stripe webhook logs (idempotency + audit trail)
CREATE TABLE webhook_logs (
    id SERIAL PRIMARY KEY,
    stripe_event_id VARCHAR(255) UNIQUE NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    status VARCHAR(20) DEFAULT 'pending',  -- pending/processed/failed
    processed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Index
CREATE UNIQUE INDEX idx_webhook_logs_stripe_event_id ON webhook_logs(stripe_event_id);
CREATE INDEX idx_webhook_logs_status ON webhook_logs(status);
CREATE INDEX idx_webhook_logs_created_at ON webhook_logs(created_at DESC);

-- Auto-purge policy (30 days)
-- Scheduled job: DELETE FROM webhook_logs WHERE created_at < NOW() - INTERVAL '30 days'
```

### 2.5. magic_links

```sql
-- Magic link tokens (TTL 24h)
CREATE TABLE magic_links (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    token UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    expires_at TIMESTAMPTZ NOT NULL DEFAULT (NOW() + INTERVAL '24 hours'),
    used_at TIMESTAMPTZ,
    ip_address INET,
    user_agent TEXT
);

-- Index
CREATE INDEX idx_magic_links_token ON magic_links(token);
CREATE INDEX idx_magic_links_user_id ON magic_links(user_id);
CREATE INDEX idx_magic_links_expired ON magic_links(expires_at) WHERE used_at IS NULL;
```

### 2.6. user_states

```sql
-- User read count state (Lazy Reset Logic)
CREATE TABLE user_states (
    user_id UUID PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    daily_read_count INT DEFAULT 0,
    last_reset_date DATE,
    timezone TEXT NOT NULL DEFAULT 'UTC',
    reset_scheduled_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Index
CREATE INDEX idx_user_states_last_reset ON user_states(last_reset_date);
```

---

## 3. Analytics Schema

### 3.1. paywall_hits

```sql
-- Track when paywall is shown
CREATE TABLE analytics.paywall_hits (
    id SERIAL PRIMARY KEY,
    user_id UUID,
    article_id UUID,
    timestamp TIMESTAMPTZ DEFAULT NOW()
);

-- Partition by month (Future optimization)
-- CREATE TABLE analytics.paywall_hits_2024_06 (...) PARTITION OF analytics.paywall_hits ...
```

### 3.2. button_ctr

```sql
-- Track upgrade button clicks
CREATE TABLE analytics.button_ctr (
    id SERIAL PRIMARY KEY,
    user_id UUID,
    event_type VARCHAR(50) NOT NULL,  -- 'upgrade_click', 'modal_close'
    session_id UUID,
    timestamp TIMESTAMPTZ DEFAULT NOW()
);
```

### 3.3. bounce_rate

```sql
-- Track users who exit within 3s of paywall
CREATE TABLE analytics.bounce_rate (
    id SERIAL PRIMARY KEY,
    user_id UUID,
    session_id UUID,
    event_type VARCHAR(50) DEFAULT 'paywall_bounce',
    timestamp TIMESTAMPTZ DEFAULT NOW(),
    session_duration_ms INT  -- < 3000ms for bounce
);
```

### 3.4. session_time

```sql
-- Track session duration
CREATE TABLE analytics.session_time (
    id SERIAL PRIMARY KEY,
    user_id UUID,
    session_id UUID,
    page_path VARCHAR(255),
    duration_ms INT,
    timestamp TIMESTAMPTZ DEFAULT NOW()
);
```

---

## 4. Relationships & Indexes

### 4.1. ER Diagram (Simplified)

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐
│   users     │─────│ subscriptions│     │  user_states │
└─────────────┘     └──────────────┘     └──────────────┘
       │                    │                    │
       │                    │                    │
       ▼                    ▼                    ▼
┌─────────────┐     ┌──────────────┐     ┌──────────────┐
│ magic_links │     │ webhook_logs │     │   content    │
└─────────────┘     └──────────────┘     └──────────────┘
                                              │
                                              ▼
                                    ┌──────────────────┐
                                    │ analytics events │
                                    └──────────────────┘
```

### 4.2. Critical Indexes

| Table | Index | Mục đích |
|-------|-------|----------|
| `users` | `email` | Quick lookup |
| `subscriptions` | `user_id` | Premium check |
| `content` | `topic + published_at` | Daily digest query |
| `magic_links` | `token` | Login lookup |
| `webhook_logs` | `stripe_event_id` | Idempotency check |

---

## 5. Migration Script

```sql
-- 01_create_schemas.sql
CREATE SCHEMA IF NOT EXISTS core;
CREATE SCHEMA IF NOT EXISTS analytics;

-- 02_create_tables.sql
-- (Copy all CREATE TABLE statements from sections 2 & 3)

-- 03_create_indexes.sql
-- (Copy all CREATE INDEX statements)

-- 04_create_extensions.sql
CREATE EXTENSION IF NOT EXISTS "pg_cron";  -- For auto-purge jobs
CREATE EXTENSION IF NOT EXISTS "pg_trgm";  -- For text search

-- 05_create_functions.sql
-- Auto-update timestamp function
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
   NEW.updated_at = NOW();
   RETURN NEW;
END;
$$ language 'plpgsql';

-- Apply to tables
CREATE TRIGGER update_users_updated_at
    BEFORE UPDATE ON users
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_subscriptions_updated_at
    BEFORE UPDATE ON subscriptions
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

-- 06_create_jobs.sql
-- Auto-purge webhook logs (30 days)
SELECT cron.schedule('purge-webhook-logs', '0 0 * * *', 
    $$DELETE FROM core.webhook_logs WHERE created_at < NOW() - INTERVAL '30 days'$$);

-- Daily digest generation (6:00 AM)
SELECT cron.schedule('generate-daily-digest', '0 6 * * *', 
    $$CALL ai_worker.generate_daily_digest()$$);
```

---

## 6. Best Practices

### 6.1. Data Integrity

| Requirement | Implementation |
|-------------|----------------|
| **Foreign Keys** | `ON DELETE CASCADE` cho user-related data |
| **Unique Constraints** | `email`, `stripe_event_id`, `video_id` |
| **Not Null** | Essential fields (email, plan, status) |
| **Check Constraints** | `plan IN ('free', 'premium')` |

### 6.2. Performance

| Optimization | Implementation |
|--------------|----------------|
| **Connection Pooling** | Prisma/TypeORM connection pool (10-20 connections) |
| **Query Optimization** | EXPLAIN ANALYZE cho critical queries |
| **Caching** | Redis cache cho JWT validation, user subscriptions |
| **Indexing** | Covering indexes cho frequently accessed columns |

### 6.3. Security

| Requirement | Implementation |
|-------------|----------------|
| **Row Level Security** | RLS policies cho multi-tenant |
| **Encryption** | PGPPGCRYPTO cho sensitive data |
| **Auditing** | `created_at`, `updated_at` timestamps |
| **Backup** | Daily pg_dump + S3 storage |

---

## 7. Checklist Deploy

### 7.1. Schema
- [ ] All tables created (core + analytics)
- [ ] All indexes created
- [ ] Triggers for `updated_at` columns
- [ ] Cron jobs for auto-purge

### 7.2. Data
- [ ] Initial data seeding (sample topics, users)
- [ ] User states initialized (daily_read_count = 0)

### 7.3. Security
- [ ] RLS policies enabled
- [ ] Service role tokens created
- [ ] Database user permissions restricted

### 7.4. Monitoring
- [ ] Query slow log enabled (>100ms)
- [ ] Connection pool alerts
- [ ] Disk usage monitoring

---

**Tài liệu này là source of truth cho PostgreSQL database schema. Mọi thay đổi schema phải qua review kiến trúc sư.**