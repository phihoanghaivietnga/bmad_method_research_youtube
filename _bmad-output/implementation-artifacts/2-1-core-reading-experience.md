# Story 2.1: Core Reading Experience & Progress Indicator

Status: review

---

## Story Foundation

### User Story Statement
As a reader of "Sniper 60s" content, I want to experience a premium reading interface with clear visual structure (Hook -> Core Mindmap -> Cliffhanger) and a scroll-based progress indicator, so that I can understand the content flow and know when I'm approaching the premium paywall section.

### Business Value
- **Core Reading Experience (FR-4):** Provides the primary interface for consuming "Sniper 60s" content
- **Visual Structure:** 3-Zone structure (Hook -> Core Mindmap -> Cliffhanger) improves content comprehension
- **Progress Awareness:** Scroll-based progress indicator creates anticipation and informs users about content remaining
- **Paywall Trigger:** Shows teaser at article 3, encouraging Free users to convert to Premium

### Functional Requirements Covered
- **FR-4:** Teaser Paywall - Kích hoạt tại bài thứ 3, cắt ngay dưới phần Hook

### Acceptance Criteria (BDD Format)
- **AC-1:** Article detail page renders with 3-Zone structure (Hook -> Core Mindmap -> Cliffhanger)
- **AC-2:** Progress Indicator displays as a scroll-based progress bar at the top of content area
- **AC-3:** Progress bar updates in real-time as user scrolls through the article
- **AC-4:** Core Mindmap section shows `backdrop-filter: blur(7px)` overlay for Free users at article 3
- **AC-5:** Progress indicator uses Zustand `paywallStore` for state management
- **AC-6:** Lazy reset logic checks timezone from user state for read count reset
- **AC-7:** Read count check happens on component mount and when user navigates to article detail

---

## Developer Context

### Technical Architecture Overview
This story implements the Core Reading Experience with:
- Scroll-based Progress Indicator using Intersection Observer or scroll event listener
- 3-Zone content rendering with Blur overlay for paywall
- Zustand state management (paywallStore + userState integration)

### Key Technical Constraints
- **Mobile-first:** UX-DR2 - Mobile-first, cuộn dọc, tối ưu cho thao tác một tay
- **Minimalist:** UX-DR1 - Typography-first, không chi tiết thừa
- **Performance:** Progress indicator should be optimized for 60fps scrolling
- **State Consistency:** Progress bar must sync with paywallStore state

### Previous Story Intelligence
Story 1-1 (user-onboarding-auth) established:
- **JWT Session Management:** HTTP-only cookies, 7-day TTL
- **Global 401 Handler:** `useUserStore.getState().setSessionExpired()`
- **State Management Pattern:** Zustand stores in `src/store/`
- **Fetch Wrapper:** `src/lib/api/fetch-wrapper.ts` with automatic auth

### Git Intelligence
N/A - First story in Epic 2.

---

## Technical Requirements

### 3.1 Progress Indicator Implementation

```typescript
// store/paywallStore.ts (NEW - to be created)
import { create } from 'zustand';

interface PaywallState {
  // State
  isPaywallUnlocked: boolean;
  blurOverlayVisible: boolean;
  dailyReadCount: number;
  progressPercent: number;  // 0-100
  contentHeight: number;
  
  // Actions
  incrementReadCount: () => void;
  unlockPaywall: () => void;
  checkReadCount: () => Promise<void>;
  updateProgress: (percent: number) => void;
  setContentHeight: (height: number) => void;
}

export const usePaywallStore = create<PaywallState>((set, get) => ({
  isPaywallUnlocked: false,
  blurOverlayVisible: false,
  dailyReadCount: 0,
  progressPercent: 0,
  contentHeight: 0,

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
        useUserStore.getState().setSessionExpired(true);
        return;
      }
      
      const data = await res.json();
      set({ 
        dailyReadCount: data.daily_read_count,
        isPaywallUnlocked: data.is_premium,
      });
      
      if (data.is_premium) {
        set({ blurOverlayVisible: false });
      } else if (data.daily_read_count >= 3) {
        set({ blurOverlayVisible: true });
      }
    } catch (error) {
      console.error('Failed to check read count:', error);
    }
  },

  updateProgress: (percent: number) => {
    // Clamp to 0-100
    const clamped = Math.max(0, Math.min(100, percent));
    set({ progressPercent: clamped });
  },

  setContentHeight: (height: number) => {
    set({ contentHeight: height });
  },
}));
```

### 3.2 Progress Indicator Component

```typescript
// components/ui/ProgressIndicator.tsx
'use client';

import { useEffect, useRef } from 'react';
import { usePaywallStore } from '@/store/paywallStore';

export default function ProgressIndicator() {
  const { progressPercent, contentHeight, updateProgress } = usePaywallStore();
  const contentRef = useRef<HTMLDivElement>(null);
  const containerRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    const handleScroll = () => {
      if (!contentRef.current || !containerRef.current) return;

      const contentRect = contentRef.current.getBoundingClientRect();
      const containerRect = containerRef.current.getBoundingClientRect();

      // Calculate scroll progress
      const scrollableHeight = containerRect.height - contentRect.height;
      const scrolled = window.scrollY - containerRect.top;
      
      // Only calculate if scrollable
      if (scrollableHeight > 0) {
        const percent = Math.min(100, Math.max(0, (scrolled / scrollableHeight) * 100));
        updateProgress(percent);
      }
    };

    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);
  }, [updateProgress]);

  return (
    <div ref={containerRef} className="fixed top-0 left-0 right-0 h-1.5 z-50 bg-gray-200">
      <div 
        className="h-full bg-gradient-to-r from-blue-600 to-indigo-600 transition-all duration-75 ease-out"
        style={{ width: `${progressPercent}%` }}
      />
    </div>
  );
}
```

### 3.3 Article Content with 3-Zone Structure

```typescript
// components/articles/ArticleContent.tsx (UPDATE)
'use client';

import { useEffect } from 'react';
import { usePaywallStore } from '@/store/paywallStore';
import ProgressIndicator from '@/components/ui/ProgressIndicator';

interface ArticleContentProps {
  hook: string;
  coreMindmap: string;
  cliffhanger: string;
  articleId: string;
}

export default function ArticleContent({ 
  hook, 
  coreMindmap, 
  cliffhanger, 
  articleId 
}: ArticleContentProps) {
  const { blurOverlayVisible, isPaywallUnlocked } = usePaywallStore();

  useEffect(() => {
    // Check read count on mount
    usePaywallStore.getState().checkReadCount();
  }, []);

  return (
    <div className="max-w-3xl mx-auto px-4 py-8">
      {/* Progress Indicator */}
      <ProgressIndicator />

      {/* Zone 1: Hook */}
      <article className="prose prose-lg max-w-none">
        <div className="mb-12">
          <h1 className="text-3xl md:text-4xl font-bold text-gray-900 mb-4">
            {hook}
          </h1>
          <div className="text-xl text-gray-600">
            {hook.substring(0, 200)}...
          </div>
        </div>

        {/* Zone 2: Core Mindmap (with paywall overlay) */}
        <div className="relative group">
          {blurOverlayVisible && !isPaywallUnlocked && (
            <div className="absolute inset-0 z-10 flex items-center justify-center pointer-events-none">
              <div className="bg-white/95 backdrop-blur-sm p-8 rounded-lg shadow-2xl text-center max-w-lg mx-4">
                <h3 className="text-2xl font-bold text-gray-900 mb-4">
                  Muốn đọc tiếp giải pháp?
                </h3>
                <p className="text-gray-600 mb-6">
                  Bạn đã đọc 3 bài viết miễn phí trong ngày. Nâng cấp lên Premium để đọc không giới hạn!
                </p>
                <button 
                  onClick={() => window.location.href = '/upgrade'}
                  className="w-full bg-gradient-to-r from-blue-600 to-indigo-600 text-white py-4 rounded-lg hover:from-blue-700 hover:to-indigo-700 transition-all shadow-lg transform hover:-translate-y-0.5"
                >
                  Nâng cấp ngay - $9/tháng
                </button>
              </div>
              
              {/* Gradient mask for blur effect */}
              <div className="absolute inset-0 bg-gradient-to-b from-transparent via-gray-200/60 to-gray-300/90 pointer-events-none" />
            </div>
          )}

          <div className={`transition-all duration-300 ${blurOverlayVisible && !isPaywallUnlocked ? 'blur-sm' : ''}`}>
            <h2 className="text-2xl font-bold text-gray-900 mb-6">
              Core Mindmap
            </h2>
            <div 
              className="prose prose-lg max-w-none text-gray-700"
              dangerouslySetInnerHTML={{ __html: coreMindmap }}
            />
          </div>
        </div>

        {/* Zone 3: Cliffhanger */}
        <div className="mt-12 p-6 bg-blue-50 rounded-xl border border-blue-100">
          <h3 className="text-xl font-bold text-blue-900 mb-4">
            Cliffhanger
          </h3>
          <div 
            className="prose prose-lg max-w-none text-blue-800"
            dangerouslySetInnerHTML={{ __html: cliffhanger }}
          />
        </div>
      </article>
    </div>
  );
}
```

### 3.4 Article Detail Page (UPDATE)

```typescript
// app/dashboard/[videoId]/page.tsx (UPDATE)
'use client';

import { useEffect, useState } from 'react';
import { useParams } from 'next/navigation';
import { usePaywallStore } from '@/store/paywallStore';
import ArticleContent from '@/components/articles/ArticleContent';

interface Article {
  id: string;
  title: string;
  hook: string;
  coreMindmap: string;
  cliffhanger: string;
  videoUrl: string;
}

export default function ArticleDetailPage() {
  const [article, setArticle] = useState<Article | null>(null);
  const [loading, setLoading] = useState(true);
  const params = useParams();

  const { setContentHeight, updateProgress } = usePaywallStore();

  useEffect(() => {
    const fetchArticle = async () => {
      try {
        const res = await fetch(`/api/content/${params.videoId}`, {
          credentials: 'include',
        });
        
        if (res.status === 401) {
          return; // Global 401 handler will trigger
        }
        
        const data = await res.json();
        setArticle(data);
      } catch (error) {
        console.error('Failed to fetch article:', error);
      } finally {
        setLoading(false);
      }
    };

    fetchArticle();
  }, [params.videoId]);

  if (loading) {
    return (
      <div className="min-h-screen flex items-center justify-center">
        <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600"></div>
      </div>
    );
  }

  if (!article) {
    return (
      <div className="min-h-screen flex items-center justify-center">
        <p className="text-gray-600">Article not found</p>
      </div>
    );
  }

  return (
    <div 
      className="min-h-screen bg-white"
      onScroll={(e) => {
        // Update content height for progress calculation
        setContentHeight(e.currentTarget.scrollHeight);
      }}
    >
      <ArticleContent 
        hook={article.hook}
        coreMindmap={article.coreMindmap}
        cliffhanger={article.cliffhanger}
        articleId={article.id}
      />
    </div>
  );
}
```

### 3.5 API Routes (NEW)

```typescript
// app/api/content/[videoId]/route.ts (NEW)
import { NextResponse } from 'next/server';
import { db } from '@/lib/db';
import { verifyJWT } from '@/lib/auth';

export async function GET(
  req: Request,
  { params }: { params: { videoId: string } }
) {
  try {
    // Verify JWT
    const { userId, timezone } = await verifyJWT(req);

    // Get article content
    const result = await db.query(
      `SELECT 
        id, 
        title, 
        hook, 
        core_mindmap, 
        cliffhanger,
        video_url
      FROM content 
      WHERE id = $1`,
      [params.videoId]
    );

    if (result.rows.length === 0) {
      return NextResponse.json({ error: 'Article not found' }, { status: 404 });
    }

    const article = result.rows[0];

    // Increment read count for Free users
    if (!article.is_premium) {
      await db.query(
        `UPDATE user_states 
         SET daily_read_count = daily_read_count + 1
         WHERE user_id = $1
         RETURNING daily_read_count`,
        [userId]
      );
    }

    return NextResponse.json({
      ...article,
      is_premium: article.is_premium,
    });
  } catch (error) {
    console.error('Failed to fetch article:', error);
    return NextResponse.json({ error: 'Internal Server Error' }, { status: 500 });
  }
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
| Database | PostgreSQL 16 | ACID compliance |

### File Structure Requirements
```
src/
├── store/
│   ├── paywallStore.ts          # NEW - Paywall state management
│   └── userState.ts             # UPDATE - Add timezone support
├── components/
│   ├── ui/
│   │   ├── ProgressIndicator.tsx   # NEW - Scroll-based progress bar
│   │   └── ArticleContent.tsx      # UPDATE - 3-Zone structure
│   └── articles/
│       └── PaywallBlur.tsx      # NEW - Teaser paywall overlay
└── app/
    └── dashboard/
        └── [videoId]/
            └── page.tsx         # UPDATE - Article detail page
```

### Testing Standards
- Progress bar updates at 60fps during scroll
- Blur overlay shows at article 3 for Free users
- Progress indicator resets when navigating to new article
- Lazy reset logic works with user timezone

---

## Dev Agent Record

### Agent Model Used
AI assistant AI Assistant (latest)

### Debug Log References
- Story created: 2026-06-19T22:38:00+07:00
- Target: Epic 2, Story 1 (2-1-core-reading-experience)

### Completion Notes List
- Pay attention to performance optimization for scroll-based progress indicator
- Ensure blur overlay only shows for Free users at article 3
- Test timezone handling for lazy reset logic
- Progress bar should work smoothly on mobile devices

### File List
- `src/store/paywallStore.ts` - NEW - Paywall state management with Zustand
- `src/components/ui/ProgressIndicator.tsx` - NEW - Scroll-based progress bar component
- `src/components/ui/ArticleContent.tsx` - NEW - 3-Zone article content structure
- `src/app/dashboard/[videoId]/page.tsx` - NEW - Article detail page
- `src/app/api/content/[videoId]/route.ts` - NEW - Content API endpoint
