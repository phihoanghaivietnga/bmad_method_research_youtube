# Kiến Trúc AI Pipeline - Reverse Funnel Curation

**Trạng thái:** FINAL  
**Người thiết kế:** Winston (System Architect)  
**Cập nhật lần cuối:** 2026-06-17

---

## 1. Tổng Quan AI Pipeline

### 1.1. Flow Diagram

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    AI CURATION WORKER (Python)                           │
│                     (Cron Job: Daily 6:00 AM)                            │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  Tầng 1: YouTube Data API Filter                                        │
│  - Query: 20-30 hạt giống channels cho mỗi Topic                       │
│  - Filter criteria: viewCount > 100, publishTime trong 24h              │
│  - Output: 100-200 video candidates                                    │
│  - Cost: YouTube API (fixed quota)                                      │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  Tầng 2: Whisper Auto-captions Filter (Cost Cap: 10 video/day/topic)   │
│  - Check if video has auto-generated captions                           │
│  - ONLY call Whisper API for videos WITH captions                      │
│  - Cost Counter: Increment mỗi khi gọi Whisper                         │
│  - Stop when counter >= 10 (per topic)                                  │
│  - Drop videos without captions (cost leak prevention)                 │
│  - Output: ~5-10 high-quality videos                                    │
│  - Cost: $0.006 × 10 = $0.06/video/day (max)                           │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  Tầng 3: LLM Extraction (Cost: Limited to 5-7 videos)                  │
│  - Input: Video with Whisper transcript                                 │
│  - Prompt: Extract Hook/Core/Cliffhanger in 60s format                 │
│  - Store results in Database                                            │
│  - Cost: ~$0.005-0.01 per video (GPT-4o-mini)                         │
│  - Total daily cost: ~$0.03-0.07                                         │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  Output: 5-7 "Sniper 60s" articles per Topic                            │
│  - Stored in PostgreSQL content table                                   │
│  - Ready for Daily Digest (7:00 AM broadcast)                          │
└──────────────────────────────────────────────────────────────────────────┘
```

### 1.2. Chi Phí Tối Đa

| Component | Cost/Call | Daily Limit | Cost/Day (per topic) |
|-----------|-----------|-------------|---------------------|
| YouTube API | $0 (fixed quota) | N/A | $0 |
| Whisper | $0.006 | 10 | $0.06 |
| LLM (GPT-4o-mini) | $0.0075 | 7 | $0.053 |
| **Total** | - | - | **~$0.11/day/topic** |

**Với 5 topics = ~$0.55/ngày** - đủ tốt cho MVP.

---

## 2. Tầng 1: YouTube Data API Filter

### 2.1. Lua Chọn Hạt Giống Channels

```python
# ai_worker/youtube_curation.py
import os
from googleapiclient.discovery import build

YOUTUBE_API_KEY = os.getenv("YOUTUBE_API_KEY")
youtube = build("youtube", "v3", developerKey=YOUTUBE_API_KEY)

# Seed channels per topic
SEED_CHANNELS = {
    "productivity": [
        "UC_x5XG1OV2P6uZZ5FSM9Ttw",  # Veritasium
        "UC9C5evsQa4aLHkJW_6zVQ6w",  # MrBeast
        # ... thêm 18 channel khác
    ],
    "technology": [
        "UCWK78YbMqE8aWbQJd6WvZ2w",  # Marques Brownlee
        "UCXuqSBlHAE6Xw-yeJI0Tl8A",  # Linus Tech Tips
    ],
    # ... other topics
}
```

### 2.2. Filter Logic

```python
def filter_videos_by_criteria(videos: list) -> list:
    """Filter videos: viewCount > 100, publishTime < 24h"""
    filtered = []
    
    for video in videos:
        # Check view count
        view_count = int(video.get('statistics', {}).get('viewCount', 0))
        if view_count < 100:
            continue
        
        # Check publish time (within 24 hours)
        publish_time = video['snippet']['publishedAt']
        if not is_within_24_hours(publish_time):
            continue
        
        filtered.append(video)
    
    return filtered
```

### 2.3. Database Schema

```sql
-- YouTube channel tracking
CREATE TABLE youtube_channels (
    channel_id VARCHAR(50) PRIMARY KEY,
    channel_title VARCHAR(255) NOT NULL,
    topic VARCHAR(100) NOT NULL,
    is_seed BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Video candidates (raw from YouTube API)
CREATE TABLE youtube_videos (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    video_id VARCHAR(50) UNIQUE NOT NULL,
    channel_id VARCHAR(50) REFERENCES youtube_channels(channel_id),
    title VARCHAR(500) NOT NULL,
    published_at TIMESTAMPTZ NOT NULL,
    view_count BIGINT DEFAULT 0,
    like_count BIGINT DEFAULT 0,
    filter_status VARCHAR(20) DEFAULT 'pending',  -- pending/filtered_out
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_youtube_videos_topic ON youtube_videos(channel_id);
CREATE INDEX idx_youtube_videos_filter_status ON youtube_videos(filter_status);
```

---

## 3. Tầng 2: Whisper Auto-captions Filter

### 3.1. Cost Cap Implementation

```python
# ai_worker/cost_cap.py
from datetime import date

class WhisperCostCap:
    """Cost cap manager để chống rò rỉ chi phí"""
    MAX_CALLS_PER_DAY = 10
    
    def __init__(self, db_client):
        self.db = db_client
    
    def check_and_increment_cap(self, topic_id: str) -> bool:
        """Check và increment cost counter. Return False nếu đã đạt cap"""
        today = date.today()
        
        # Query current count
        result = self.db.query(
            """
            SELECT call_count 
            FROM ai_cost_logs 
            WHERE topic_id = %s AND call_date = %s
            """,
            [topic_id, today]
        )
        
        if result.rows:
            current_count = result.rows[0]['call_count']
        else:
            current_count = 0
        
        # Check cap
        if current_count >= self.MAX_CALLS_PER_DAY:
            print(f"[Cost Cap] {topic_id} reached limit: {current_count}/{self.MAX_CALLS_PER_DAY}")
            return False
        
        # Increment
        self.db.execute(
            """
            INSERT INTO ai_cost_logs (topic_id, call_date, call_count)
            VALUES (%s, %s, 1)
            ON CONFLICT (topic_id, call_date) 
            DO UPDATE SET call_count = ai_cost_logs.call_count + 1
            """,
            [topic_id, today]
        )
        
        return True
```

### 3.2. Video Processing Pipeline

```python
# ai_worker/process_video.py
import os
import whisper
from cost_cap import WhisperCostCap

cost_cap = WhisperCostCap(db_client)

def process_video(video_id: str, topic_id: str) -> dict:
    """Process single video: download audio -> Whisper -> check captions"""
    
    # Step 1: Download video audio
    audio_path = download_video_audio(video_id)
    
    # Step 2: Check auto-captions availability
    has_auto_captions = check_auto_captions(video_id)
    
    if not has_auto_captions:
        print(f"[Skip] {video_id} has no auto-captions")
        return {"status": "skipped", "reason": "no_auto_captions"}
    
    # Step 3: Check Cost Cap
    if not cost_cap.check_and_increment_cap(topic_id):
        print(f"[Skip] {video_id} cost cap reached")
        return {"status": "skipped", "reason": "cost_cap_reached"}
    
    # Step 4: Call Whisper API
    try:
        model = whisper.load_model("base")
        result = model.transcribe(audio_path, language="en")
        
        return {
            "status": "success",
            "transcript": result["text"],
            "language": result["language"]
        }
    except Exception as e:
        print(f"[Error] Whisper failed for {video_id}: {str(e)}")
        return {"status": "failed", "error": str(e)}
```

### 3.3. Database Schema

```sql
-- AI Cost Logs (Track Whisper API calls)
CREATE TABLE ai_cost_logs (
    id SERIAL PRIMARY KEY,
    topic_id UUID NOT NULL REFERENCES topics(id),
    call_date DATE NOT NULL,
    call_count INT DEFAULT 0,
    last_call_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(topic_id, call_date)
);

-- Video processing results
CREATE TABLE video_processing_results (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    video_id VARCHAR(50) NOT NULL,
    status VARCHAR(20) NOT NULL,  -- success/failed/skipped
    transcript TEXT,
    error_message TEXT,
    whisper_call_timestamp TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_video_processing_video_id ON video_processing_results(video_id);
```

---

## 4. Tầng 3: LLM Extraction

### 4.1. Prompt Template

```python
# ai_worker/llm_prompts.py
LLM_PROMPT = """
You are an expert content curator for a YouTube summary newsletter called "Sniper 60s". 
Your task is to extract the most engaging and valuable content from a video transcript.

Input: A YouTube video transcript (Vietnamese or English)

Output format: JSON with exactly these 3 fields:

{
  "hook": "A 1-2 sentence hook that grabs attention and makes readers want to know more. 
           Use curiosity gap, surprising fact, or bold claim.",
  
  "core": {
    "main_idea": "The central thesis of the video (1 sentence)",
    "key_points": [
      "Point 1 that supports the main idea",
      "Point 2 with evidence or example",
      "Point 3 with practical application"
    ],
    "takeaways": [
      "Actionable takeaway 1",
      "Actionable takeaway 2",
      "Actionable takeaway 3"
    ]
  },
  
  "cliffhanger": "A teaser that creates curiosity for the next video in the series. 
                 Pose a question or hint at more value coming."
}

Constraints:
- Hook must be under 30 words
- Core mindmap must be in Vietnamese if video is Vietnamese, English otherwise
- Cliffhanger must be under 20 words
- Keep tone professional but engaging
- Never include promotional language
"""

def extract_with_llm(transcript: str, model: str = "gpt-4o-mini") -> dict:
    """Call LLM API to extract Hook/Core/Cliffhanger"""
    
    response = openai.ChatCompletion.create(
        model=model,
        messages=[
            {"role": "system", "content": LLM_PROMPT},
            {"role": "user", "content": f"Transcript:\n{transcript[:15000]}"}  # 15k token limit
        ],
        temperature=0.7,
        max_tokens=2000,
        response_format={"type": "json_object"}
    )
    
    return json.loads(response.choices[0].message.content)
```

### 4.2. LLM Cost Tracking

```python
# ai_worker/llm_cost_tracker.py
class LLMApiCostTracker:
    """Track LLM API costs"""
    MAX_VIDEOS_PER_TOPIC = 7  # Limit to 7 videos per topic per day
    
    def check_and_reserve_slot(self, topic_id: str) -> bool:
        """Check if we can process more videos for this topic"""
        today = date.today()
        
        result = self.db.query(
            """
            SELECT COUNT(*) as processed_count 
            FROM content 
            WHERE topic = %s 
              AND DATE(created_at) = %s
            """,
            [topic_id, today]
        )
        
        return result.rows[0]['processed_count'] < self.MAX_VIDEOS_PER_TOPIC
```

### 4.3. Full Pipeline Integration

```python
# ai_worker/pipeline.py
from cost_cap import WhisperCostCap
from llm_prompts import extract_with_llm
from llm_cost_tracker import LLMApiCostTracker

def run_daily_curation_pipeline():
    """Main pipeline: YouTube -> Whisper -> LLM -> Store"""
    
    cost_cap = WhisperCostCap(db_client)
    llm_tracker = LLMApiCostTracker()
    
    # Get all topics
    topics = db.query("SELECT id, name FROM topics")
    
    for topic in topics:
        topic_id = topic['id']
        topic_name = topic['name']
        
        print(f"[Pipeline] Processing topic: {topic_name}")
        
        # Step 1: Get video candidates from YouTube
        videos = get_youtube_video_candidates(topic_name, max_results=50)
        
        for video in videos:
            video_id = video['video_id']
            
            # Step 2: Process with Whisper (with cost cap)
            whisper_result = process_video(video_id, topic_id)
            
            if whisper_result['status'] != 'success':
                continue
            
            transcript = whisper_result['transcript']
            
            # Step 3: Check LLM cost slot
            if not llm_tracker.check_and_reserve_slot(topic_id):
                print(f"[Skip] {video_id} LLM slot reached")
                break
            
            # Step 4: Extract with LLM
            extracted = extract_with_llm(transcript)
            
            # Step 5: Store to database
            db.execute(
                """
                INSERT INTO content (video_id, title, thumbnail_url, channel_name, 
                                     hook, core, cliffhanger, topic)
                VALUES (%s, %s, %s, %s, %s, %s::jsonb, %s, %s)
                """,
                [
                    video_id,
                    video['title'],
                    video['thumbnail_url'],
                    video['channel_title'],
                    extracted['hook'],
                    json.dumps(extracted['core']),
                    extracted['cliffhanger'],
                    topic_name
                ]
            )
            
            print(f"[Success] Extracted: {video_id}")
            
            # Stop if we have enough videos for this topic
            if llm_tracker.check_and_reserve_slot(topic_id) == False:
                break
```

---

## 5. Cron Job Setup

### 5.1. Vercel Cron (Serverless)

```javascript
// api/cron/daily-ai-curation/route.ts
import { NextResponse } from 'next/server';

export async function GET() {
  // Trigger Python worker via HTTP (or use Vercel Cron)
  const response = await fetch(
    process.env.AI_WORKER_URL + '/run-daily-pipeline',
    { method: 'POST' }
  );
  
  return NextResponse.json({ status: 'triggered' });
}
```

### 5.2. Python Worker (Dedicated Server)

```python
# ai_worker/main.py
from fastapi import FastAPI
import schedule
import time
import threading

app = FastAPI()

def daily_curation_job():
    """Run curation pipeline"""
    from pipeline import run_daily_curation_pipeline
    run_daily_curation_pipeline()

# Schedule: Run at 6:00 AM daily
schedule.every().day.at("06:00").do(daily_curation_job)

def run_scheduler():
    while True:
        schedule.run_pending()
        time.sleep(60)

if __name__ == "__main__":
    # Start scheduler in background
    scheduler_thread = threading.Thread(target=run_scheduler, daemon=True)
    scheduler_thread.start()
    
    # Start FastAPI server
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

---

## 6. Monitoring & Alerts

### 6.1. Log Metrics

```python
# ai_worker/metrics.py
import logging

class CurationMetrics:
    def __init__(self, db_client):
        self.db = db_client
    
    def log_pipeline_run(self, topic_id: str, stats: dict):
        """Log pipeline execution stats"""
        self.db.execute(
            """
            INSERT INTO ai_pipeline_logs 
            (topic_id, videos_queried, videos_with_captions, 
             whisper_calls, llm_calls, success_count, failed_count, 
             duration_seconds, run_timestamp)
            VALUES (%s, %s, %s, %s, %s, %s, %s, %s, NOW())
            """,
            [
                topic_id,
                stats['videos_queried'],
                stats['videos_with_captions'],
                stats['whisper_calls'],
                stats['llm_calls'],
                stats['success_count'],
                stats['failed_count'],
                stats['duration_seconds']
            ]
        )

# Usage
metrics = CurationMetrics(db_client)
metrics.log_pipeline_run(topic_id, {
    'videos_queried': 50,
    'videos_with_captions': 12,
    'whisper_calls': 10,
    'llm_calls': 7,
    'success_count': 5,
    'failed_count': 2,
    'duration_seconds': 125
})
```

### 6.2. Database Schema

```sql
-- Pipeline execution logs
CREATE TABLE ai_pipeline_logs (
    id SERIAL PRIMARY KEY,
    topic_id UUID REFERENCES topics(id),
    videos_queried INT DEFAULT 0,
    videos_with_captions INT DEFAULT 0,
    whisper_calls INT DEFAULT 0,
    llm_calls INT DEFAULT 0,
    success_count INT DEFAULT 0,
    failed_count INT DEFAULT 0,
    duration_seconds INT,
    run_timestamp TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_ai_pipeline_logs_topic ON ai_pipeline_logs(topic_id);
CREATE INDEX idx_ai_pipeline_logs_timestamp ON ai_pipeline_logs(run_timestamp DESC);
```

---

## 7. Checklist Deploy

### 7.1. AI Worker
- [ ] Python environment setup (3.12)
- [ ] Whisper base model downloaded
- [ ] OpenAI API key configured
- [ ] YouTube Data API key configured
- [ ] Cost cap initialized (ai_cost_logs)

### 7.2. Cron Job
- [ ] Schedule每日 6:00 AM
- [ ] Error handling + retry logic
- [ ] Monitoring alerts (if duration > 10min)

### 7.3. Monitoring
- [ ] AI cost dashboard (Whisper vs LLM)
- [ ] Pipeline success rate alerts
- [ ] Daily digest count tracking

---

**Tài liệu này là chi tiết kỹ thuật cho AI Worker pipeline. Mọi thay đổi cost cap logic phải qua review kiến trúc sư.**