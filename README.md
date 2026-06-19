# Sniper 60s - Authentication and Subscription System

## Overview

This project implements a passwordless authentication system with subscription management for a content platform called "Sniper 60s".

## Features

- **Magic Link Authentication**: Passwordless login via email links
- **JWT Session Management**: Secure session handling with HTTP-only cookies
- **Daily Read Count**: Track and limit daily content reads with timezone-based lazy reset
- **Subscription Tiers**: Free (1 topic, limited reads) and Premium (unlimited topics, no limits)
- **Topic Management**: Users can select topics they're interested in

## Project Structure

```
src/
├── app/
│   ├── api/
│   │   └── auth/
│   │       ├── magic-link/          # Send magic link email
│   │       ├── verify-magic-link/   # Verify token and create session
│   │       └── session/             # Get/refresh session
│   ├── dashboard/                   # Protected dashboard
│   ├── login/                       # Login pages
│   │   ├── [token]/                 # Token verification page
│   │   └── page.tsx                 # Email input form
│   ├── topic/
│   │   └── select/                  # Topic selection page
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx                     # Home page
├── lib/
│   ├── auth/
│   │   ├── jwt.ts                   # JWT token generation/verification
│   │   └── magic-link.ts            # Magic link token generation
│   ├── db/
│   │   ├── connection.ts            # PostgreSQL connection pool
│   │   ├── queries.ts               # Database queries
│   │   └── schema.ts                # Database schema definitions
│   └── env.ts                       # Environment configuration
├── middleware.ts                    # Route protection middleware
├── types/                           # TypeScript type definitions
└── services/                        # Service integrations (SendGrid, Stripe)
```

## Database Schema

### Core Tables
- `core.users`: User accounts
- `core.magic_links`: Passwordless login tokens
- `core.sessions`: Active JWT sessions
- `core.subscriptions`: Topic subscriptions with tier info
- `core.user_states`: Daily read count and timezone tracking

### Analytics Schema
- `analytics.session_events`: User event tracking
- `analytics.paywall_hits`: Paywall interaction tracking
- `analytics.button_ctr`: Button click tracking
- `analytics.bounce_rate`: Bounce rate tracking
- `analytics.session_time`: Session duration tracking

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Environment Variables

Create a `.env.local` file in the `src` directory:

```env
# Database Configuration
POSTGRES_URL=postgresql://user:password@localhost:5432/sniper60s
POSTGRES_SSL=true

# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key-change-in-production
JWT_EXPIRES_IN=7d

# Magic Link Configuration
MAGIC_LINK_SECRET=your-magic-link-secret-key-change-in-production
MAGIC_LINK_EXPIRES_IN=24h

# SendGrid Configuration
SENDGRID_API_KEY=your-sendgrid-api-key
SENDGRID_FROM_EMAIL=noreply@sniper60s.com

# App Configuration
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### 3. Run Database Migrations

Run the schema migrations from `src/lib/db/schema.ts` in your PostgreSQL database.

### 4. Start Development Server

```bash
npm run dev
```

### 5. Build for Production

```bash
npm run build
npm start
```

## API Endpoints

### Authentication

- `POST /api/auth/magic-link` - Send magic link to email
- `POST /api/auth/verify-magic-link` - Verify token and create session
- `GET /api/auth/session` - Get current session
- `POST /api/auth/session/refresh` - Refresh session

### Subscription

- `POST /api/subscription` - Create/update subscription
- `GET /api/subscription` - Get user subscriptions

### User

- `GET /api/user/read-count` - Get daily read count
- `POST /api/user/read-count` - Increment read count

## Middleware Protection

The middleware protects the following routes:
- `/dashboard`
- `/topic/*`
- `/settings`

## Notes

- The database schema includes auto-purge policies for analytics data (30-day retention)
- Magic links expire after 24 hours by default
- JWT tokens expire after 7 days by default
- Sessions can be refreshed within 24 hours of expiry
- Daily read counts use lazy timezone-based resets