# Reddit Scout

A skill for discovering Reddit posts in real time and filtering them by relevance to your product or topic — so you only see threads worth engaging with.

## What It Does

Reddit Scout fetches recent posts from one or more subreddits, then runs them through an LLM-based relevance filter. You get back a short list of posts that genuinely match your criteria, each with a one-line explanation of why it matters.

The typical output is a table: post title, relevance reason, and direct link. No noise, no manual scrolling through r/new.

## How It Works

Two stages, kept deliberately separate:

**1. Fetch** — A Python script (`scripts/reddit_scout.py`) pulls posts from the [Arctic Shift API](https://arctic-shift.photon-reddit.com), which mirrors Reddit's data with 5–12 minute freshness. If Arctic Shift is down, it falls back to Reddit's RSS feed automatically. Multiple subreddits are fetched in parallel.

**2. Filter** — The raw posts are sent to an LLM (Claude Haiku by default) with your product description or search criteria. The model scores each post 1–10 and returns only those scoring 7+, with a specific reason tying the post to your criteria. No vague "relates to AI" answers — the connection must be named.

An optional third stage adds **marketing-fit analysis**: a stricter GO/NO-GO judgment on whether commenting would be appropriate, plus a draft comment that passes the "would this get upvoted even without the product mention?" test.

## Usage

```bash
# Basic: one subreddit, last 2 hours, 50 posts max
python3 scripts/reddit_scout.py AI_Agents 2 50

# Multiple subreddits, last 6 hours
python3 scripts/reddit_scout.py AI_Agents,ClaudeAI,SideProject 6 100

# Full untruncated post text (for deep analysis)
python3 scripts/reddit_scout.py AI_Agents 6 50 0
```

Output is JSON to stdout — pipe it to the filtering step or consume directly.

## Requirements

- Python 3.8+
- No external dependencies (uses only stdlib: `urllib`, `json`, `xml.etree`, `concurrent.futures`)
- For the AI filtering step: access to an OpenAI-compatible API endpoint (any provider works)

## Data Sources

| Source | Freshness | Rate Limit | Data |
|--------|-----------|------------|------|
| Arctic Shift API | 5–12 min | ~1000 req/window | Full: title, score, comments, selftext, flair |
| Reddit RSS (fallback) | Real-time | 2–3 req then 30s cooldown | Basic: title, author, link |

The JSON API (`reddit.com/.json`) is permanently blocked from datacenter IPs. PullPush has a 430-day lag. These are dead ends — don't bother.

## File Structure

```
├── SKILL.md                     # Skill definition (when/how to invoke)
├── scripts/
│   └── reddit_scout.py          # Fetch script (Arctic Shift + RSS fallback)
└── references/
    ├── methods.md               # What works, what doesn't, and why
    ├── filtering.md             # Relevance filtering prompts and model selection
    └── marketing-fit.md         # GO/NO-GO scoring for actual comment promotion
```

## Filtering Example

Given criteria like "people struggling with deploying AI agents to production":

- "How do I keep my AI agent running 24/7?" — **Score 10** (direct need)
- "Claude built my app, can't deploy it" — **Score 9** (deployment pain)
- "Best vector database for RAG?" — **Score 3** (tangential, skip)

The filter is strict by design. A post about "AI" is not automatically relevant to every AI product.

## Limitations

- Arctic Shift has a 5–12 minute delay on popular subreddits (not truly real-time)
- Posts removed by Reddit's spam filter within seconds of posting cannot be recovered by any external method
- RSS fallback lacks score and comment count data
- The 100-post-per-request cap requires pagination for high-volume windows (handled automatically)

## License

MIT
