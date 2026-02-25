# 📰 Nivaran News Automation System

> **Automated Hourly Global Health & Education News Collection, AI Rewriting, and Publishing**

## 🎯 Overview

This system automatically:
- 🔍 Fetches global health & education news from 18+ trusted sources every hour
- 🤖 Uses Gemini AI to rewrite articles professionally
- 📝 Publishes to your website
- 📱 Sends Telegram notifications
- 🚀 Auto-pushes to GitHub and deploys via Vercel

## ✨ Features

### Core Functionality
- ✅ **18 Trusted RSS Sources**: WHO, UN, BBC, NYT, Guardian, Reuters, etc.
- ✅ **Smart Filtering**: 70% Healthcare, 30% Education, excludes Nepal-specific news
- ✅ **AI-Powered Rewriting**: Gemini AI rewrites in professional journalistic style
- ✅ **Quality Scoring**: Ranks articles by credibility, relevance, freshness
- ✅ **Image Handling**: Extracts from source or AI-generates fallback
- ✅ **Hourly Automation**: Runs via Supervisor or Cron
- ✅ **Telegram Notifications**: Real-time updates on published articles
- ✅ **Admin Portal**: Web-based control panel

### Target
- **Frequency**: Every hour (24 articles/day)
- **Goal**: 12-16 quality articles per 12 hours
- **Focus**: Global scope, excluding Nepal

## 🚀 Quick Start

### Prerequisites
- Python 3.11+
- Gemini API Key
- Telegram Bot Token
- GitHub Repository
- Server with persistent access (VPS, cloud VM, etc.)

### Installation

1. **Clone Repository**
```bash
git clone https://github.com/ms478293/nivaran-news-automation.git
cd nivaran-news-automation
```

2. **Configure Environment**
```bash
cp .env.example .env.automation
# Edit .env.automation with your credentials
```

3. **Test Manual Run**
```bash
bash scripts/run_automation.sh
```

4. **Start Hourly Automation**
```bash
bash scripts/setup_supervisor.sh
```

## 📁 Project Structure

```
nivaran-news-automation/
├── scripts/
│   ├── global_news_task.py          # Main automation script (2680 lines)
│   ├── run_automation.sh            # Wrapper with logging
│   ├── telegram_notifier.py         # Telegram integration
│   ├── setup_supervisor.sh          # Install automation service
│   ├── stop_supervisor.sh           # Stop automation
│   ├── global-news.sources.json     # RSS feed sources
│   └── publish-article.mjs          # Publishing script
├── logs/
│   └── automation/                  # Log files
├── src/
│   └── blogs/
│       └── global/                  # Published articles (MDX)
├── .env.automation                  # Credentials (DO NOT COMMIT)
├── .gitignore
├── README.md                        # This file
└── SETUP_GUIDE.md                   # Detailed setup instructions
```

## ⚙️ Configuration

### Required Environment Variables

```bash
# Gemini AI
GEMINI_API_KEY=your_gemini_api_key

# Telegram
TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_CHAT_ID=your_chat_id

# GitHub
GITHUB_TOKEN=your_github_token
GITHUB_REPO=username/repository

# Vercel (optional)
VERCEL_TOKEN=your_vercel_token

# Admin Portal
ADMIN_USERNAME=admin
ADMIN_PASSWORD=your_secure_password

# Automation Settings
NEWS_AUTOMATION_ENABLED=true
NEWS_AUTOMATION_INTERVAL_HOURS=1
```

## 📊 How It Works

### Workflow

1. **RSS Feed Collection**
   - Fetches from 18 trusted sources
   - Parses and extracts article data

2. **Filtering & Scoring**
   - Excludes Nepal-specific news
   - Scores by: credibility, relevance, freshness, global impact
   - Focuses on healthcare (70%) and education (30%)

3. **Selection**
   - Picks top 3 candidates
   - Selects best 1 based on quality score

4. **AI Rewriting**
   - Gemini AI rewrites in professional style
   - 800-1500 words
   - Maintains factual accuracy

5. **Image Handling**
   - Attempts to extract from source
   - Falls back to AI generation if needed

6. **Publishing**
   - Creates MDX file
   - Commits to GitHub
   - Triggers Vercel deployment

7. **Notification**
   - Sends Telegram message with article link

### Automation Methods

**Supervisor (Recommended)**
```bash
bash scripts/setup_supervisor.sh
# Runs in background, auto-starts on boot
```

**Cron (Alternative)**
```bash
bash scripts/setup_cron.sh
# Traditional Unix scheduler
```

## 📱 Telegram Notifications

You'll receive notifications for:

✅ **Article Published**
```
✅ Global News Published!

📰 [Article Title]

📊 Quality Score: 85.5
📝 Word Count: 1250

🔗 Read Article
📎 Source
```

⏭️ **No Candidates**
```
⏭️ News Automation Skipped

ℹ️ No suitable candidates found this hour.
Will retry in the next cycle.
```

❌ **Error Occurred**
```
❌ News Automation Failed

⚠️ Error: [Error details]
🔧 Check logs for details.
```

## 🎛️ Admin Portal

*Note: Admin portal requires Next.js integration (see SETUP_GUIDE.md)*

**Features:**
- View automation status
- See statistics (24h/total articles)
- Manual trigger
- Pause/Resume automation
- View real-time logs

## 📋 Commands

### Control
```bash
# Start automation
bash scripts/setup_supervisor.sh

# Stop automation
supervisorctl stop news-automation

# Restart automation
supervisorctl restart news-automation

# Check status
supervisorctl status news-automation
```

### Monitoring
```bash
# View latest logs
tail -f logs/automation/latest.log

# Check status file
cat logs/automation/status.json

# View automation stats
ls -lh src/blogs/global/
```

### Manual Operations
```bash
# Test run (immediate)
bash scripts/run_automation.sh

# Test Telegram
python3 scripts/telegram_notifier.py

# Validate setup
bash scripts/test_automation.sh
```

## 🔧 Troubleshooting

### Automation Not Running

1. **Check if service is running:**
```bash
supervisorctl status news-automation
```

2. **View error logs:**
```bash
tail -50 logs/automation/latest.log
```

3. **Verify environment:**
```bash
source .env.automation
echo $GEMINI_API_KEY
```

### No Telegram Notifications

1. **Test bot:**
```bash
export TELEGRAM_BOT_TOKEN="your_token"
export TELEGRAM_CHAT_ID="your_chat_id"
python3 scripts/telegram_notifier.py
```

2. **Check credentials in `.env.automation`**

3. **Ensure you've started chat with bot**

### Articles Not Publishing

1. **Check Gemini API key validity**
2. **Verify GitHub token permissions**
3. **Review logs for specific errors**
4. **Test manual run: `bash scripts/run_automation.sh`**

## 📈 Performance

- **RSS Fetch**: ~5-10 seconds
- **AI Rewriting**: ~15-30 seconds
- **Total Execution**: ~30-60 seconds per run
- **CPU Usage**: Low (runs once per hour)
- **Memory**: ~200-300 MB during execution

## 🔒 Security

- ⚠️ **Never commit** `.env.automation`
- 🔐 Use strong admin password
- 🛡️ Restrict API keys to necessary permissions
- 🔑 Rotate tokens periodically
- 📝 Review logs regularly

## 📦 Dependencies

### Python
- `urllib` (built-in)
- `json` (built-in)
- `Pillow` (for image processing)

### System
- `supervisor` or `cron`
- `bash`
- `git`

## 🌐 RSS Sources

1. WHO (World Health Organization)
2. UN News
3. BBC Health
4. New York Times Health
5. The Guardian Global Development
6. Reuters Health
7. NPR Health News
8. UNICEF
9. UNESCO
10. Global Health Now
11. Health Affairs
12. Medical News Today
13. ScienceDaily Health
14. Education Week
15. Times Higher Education
16. University World News
17. Education Dive
18. The Chronicle of Higher Education

## 📄 License

MIT License - See LICENSE file

## 🤝 Support

For issues or questions:
1. Check logs: `tail -f logs/automation/latest.log`
2. Review SETUP_GUIDE.md
3. Contact: automation@nivaranfoundation.org

## 🎉 Credits

Built for **Nivaran Foundation** - Making a difference in global health and education.

---

**Status**: ✅ Production Ready
**Version**: 1.0.0
**Last Updated**: February 2026