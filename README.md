# 🤖 Autonomous 24/7 AI News Aggregator & Autoposter for Telegram

> **Lightweight, zero-maintenance Python pipeline** that monitors RSS feeds, filters by topic & keywords, deduplicates via SQLite, rewrites/summarizes with `GPT-4o-mini`, sanitizes Telegram HTML tags, and publishes automatically 24/7 for **~\$5–\$7/month**.

🇬🇧 **Get the Complete Turnkey Source Code & VPS Setup Guide (EN):** [Download via Boosty](https://boosty.to) | [Alternative Checkout via Lava.top](https://lava.top)
 
🇷🇺 **[Скачать готовый коробочный скрипт + инструкцию запуска на VPS (RU)](https://boosty.to)**

---

## ⚙️ How the Pipeline Works

Instead of heavy no-code orchestrators or expensive SaaS tools, this bot runs as a single lightweight `systemd` background service on any basic Ubuntu VPS (512 MB RAM is enough):

```text
[Multiple RSS Feeds]
        │
        ▼
[Keyword & Topic Filter] ──► (Skips irrelevant noise)
        │
        ▼
[SQLite Deduplicator]    ──► (Checks URL & title hash; 0% duplicate posts)
        │
        ▼
[LLM Rewriter / Summarizer]  (OpenAI / OpenRouter / compatible API via GPT-4o-mini)
        │
        ▼
[Telegram HTML Sanitizer]──► (Prevents "Bad Request: can't parse entities" crashes)
        │
        ▼
[aiogram 3 Publisher]    ──► (Posts cleanly to your Telegram channel with source link)
```

---

## 🧩 Configuration-Driven Setup (`.env` Preview)

No need to touch Python code to launch a new niche channel (Tech, Crypto, AI, Marketing, Local News). Everything is controlled via `.env`:

```env
# Telegram Settings
BOT_TOKEN=123456789:ABCdefGHIjklMNOpqrSTUvwxYZ
CHANNEL_ID=@your_telegram_channel

# LLM Settings (Works with OpenAI, OpenRouter, or any OpenAI-compatible endpoint)
LLM_API_KEY=sk-proj-xxxxxxxxxxxxxxxxxxxx
LLM_BASE_URL=https://openai.com
LLM_MODEL=gpt-4o-mini

# Niche & Filtering
CHANNEL_TOPIC=Artificial Intelligence, LLMs, and Developer Tools
KEYWORDS=AI,LLM,OpenAI,Python,Agent,Release,Open-Source
RSS_FEEDS=https://hnrss.org

# Scheduling & Rate Limits
CHECK_INTERVAL_SECONDS=900
MAX_POSTS_PER_CYCLE=2
```

---

## 🛡️ Built-in Production Safeguards

* **Zero Duplicate Posts**: Uses a local SQLite database (`posted_news.db`) to track processed article links and normalized titles across restarts.
* **Crash-Proof HTML Formatting**: LLMs often generate unsupported HTML tags (`<p>`, `<br>`, `<ul>`) that cause Telegram Bot API `400 Bad Request` errors. A built-in regex sanitizer strips/converts invalid tags before sending.
* **Ultra-Low Running Cost**: Using `gpt-4o-mini`, generating 10–15 curated posts per day costs less than **$0.15/day** (~$4–$5/month total).
* **24/7 Auto-Restart**: Includes a ready-to-copy `systemd` service unit file so the bot recovers automatically after network hiccups or server reboots.

---

## 📦 What's Included in the Full Turnkey Kit?

* ✅ **`poster.py`**: Clean, modular, production-tested Python 3.11+ script (`aiogram 3` + `openai` + `feedparser` + `sqlite3`).
* ✅ **`.env.example` & `requirements.txt`**: Ready to install and configure in 5 minutes.
* ✅ **Step-by-Step Ubuntu VPS Deployment Guide (`README.md`)**: Exact terminal commands from fresh server setup to running `systemd` background daemon.

---

## 🚀 Download the Complete Archive

* 🌍 **International (USD / EUR / Card)**: [Get Full Python Kit on Boosty (EN)](https://boosty.to) or [Buy via Lava.top (Mirror)](https://lava.top)

* 🇷🇺 **Для пользователей из РФ (Карты РФ / СБП)**: [Получить готовый комплект на Boosty (RU)](https://boosty.to)

---

### Tech Stack
`Python 3.11+` • `aiogram 3` • `OpenAI API (GPT-4o-mini)` • `feedparser` • `SQLite` • `systemd`
