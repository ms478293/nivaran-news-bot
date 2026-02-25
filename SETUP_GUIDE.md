# 📘 Complete Setup Guide - Nivaran News Automation

## 🎯 What This System Does

Automatically publishes 12-16 high-quality global health & education news articles per day:
- **Sources**: WHO, UN, BBC, NYT, Reuters, Guardian, and 12 more trusted outlets
- **AI-Powered**: Gemini AI rewrites articles professionally  
- **Smart Filtering**: Healthcare (70%), Education (30%), Global scope only
- **Notifications**: Real-time Telegram updates
- **Publishing**: Auto-commits to GitHub, deploys via Vercel

---

## 📋 Prerequisites

### 1. Server Requirements
- **OS**: Linux (Ubuntu, Debian, CentOS, etc.)
- **Python**: 3.11 or higher
- **RAM**: Minimum 1GB
- **Disk**: 5GB free space
- **Access**: SSH with sudo privileges

### 2. Required Accounts & Keys

#### A. Gemini API Key
1. Go to: https://makersuite.google.com/app/apikey
2. Click "Create API Key"
3. Copy the key (starts with `AIza...`)

#### B. Telegram Bot
1. Open Telegram, search for `@BotFather`
2. Send `/newbot` command
3. Follow instructions to create bot
4. Copy the **Bot Token** (format: `1234567890:ABCdef...`)
5. Search for `@userinfobot` on Telegram
6. Send it any message
7. Copy your **Chat ID** (a number like `123456789`)

#### C. GitHub Token
1. Go to: https://github.com/settings/tokens
2. Click "Generate new token" → "Generate new token (classic)"
3. Select scopes: `repo` (all), `workflow`
4. Generate and copy the token (starts with `ghp_...`)

#### D. Vercel Token (Optional)
1. Go to: https://vercel.com/account/tokens
2. Create new token
3. Copy it (starts with `vcp_...`)

---

## 🚀 Installation Steps

### Step 1: Clone Repository

```bash
# SSH into your server
ssh your-username@your-server-ip

# Clone the repository
git clone https://github.com/ms478293/nivaran-news-automation.git

# Navigate to directory
cd nivaran-news-automation
```

### Step 2: Configure Environment

```bash
# Copy example file
cp .env.example .env.automation

# Edit with your favorite editor
nano .env.automation
# or
vim .env.automation
```

**Fill in your credentials:**

```bash
# Gemini AI
GEMINI_API_KEY=AIzaSyBqRNO7sIXAKFYO8Bu_h-ohN1dnTcqJle4

# Telegram
TELEGRAM_BOT_TOKEN=8797139309:AAGhAWmuWqTaOvmAnYRV0rxNKVpfSNRvtaU
TELEGRAM_CHAT_ID=8527221915

# GitHub
GITHUB_TOKEN=ghp_YourGitHubTokenHere
GITHUB_REPO=ms478293/nivaran-news-automation

# Vercel (optional)
VERCEL_TOKEN=vcp_YourVercelTokenHere

# Admin Portal
ADMIN_USERNAME=admin
ADMIN_PASSWORD=YourSecurePassword123!

# Settings
NEWS_AUTOMATION_ENABLED=true
NEWS_AUTOMATION_INTERVAL_HOURS=1
```

Save and exit (Ctrl+X, then Y, then Enter in nano).

### Step 3: Install Dependencies

```bash
# Update package manager
sudo apt update

# Install Python if needed
python3 --version || sudo apt install python3 python3-pip -y

# Install Pillow for image processing
pip3 install Pillow

# Install Supervisor
sudo apt install supervisor -y
```

### Step 4: Test Manual Run

```bash
# Load environment variables
source .env.automation

# Run automation once
bash scripts/run_automation.sh
```

**What should happen:**
- Script searches for news (takes 30-60 seconds)
- Selects and rewrites an article
- Creates MDX file in `src/blogs/global/`
- (If GitHub credentials provided) Pushes to repo
- Sends Telegram notification

**Check your Telegram** - you should receive a notification!

### Step 5: Enable Hourly Automation

**Option A: Using Supervisor (Recommended)**

```bash
bash scripts/setup_supervisor.sh
```

**Option B: Using Cron**

```bash
bash scripts/setup_cron.sh
```

### Step 6: Verify It's Running

**For Supervisor:**
```bash
supervisorctl status news-automation
# Should show: RUNNING
```

**For Cron:**
```bash
crontab -l
# Should show: 0 * * * * cd /home/.../nivaran-news-automation && ...
```

---

## 📊 Monitoring & Maintenance

### View Logs

**Real-time monitoring:**
```bash
tail -f logs/automation/latest.log
```

**Last 50 lines:**
```bash
tail -50 logs/automation/latest.log
```

**Check status:**
```bash
cat logs/automation/status.json
```

### Check Statistics

```bash
# Count published articles
ls -1 src/blogs/global/*.mdx | wc -l

# View recent articles
ls -lt src/blogs/global/ | head -10
```

### Control Commands

**Stop automation:**
```bash
supervisorctl stop news-automation
```

**Start automation:**
```bash
supervisorctl start news-automation
```

**Restart automation:**
```bash
supervisorctl restart news-automation
```

**Pause temporarily:**
Edit `.env.automation`:
```bash
NEWS_AUTOMATION_ENABLED=false
```

Then restart:
```bash
supervisorctl restart news-automation
```

---

## 🔧 Troubleshooting

### Issue: "No logs available yet"

**Solution:**
1. Check if automation is running:
```bash
supervisorctl status news-automation
```

2. Manually trigger:
```bash
bash scripts/run_automation.sh
```

3. Check for errors:
```bash
tail -50 logs/automation/latest.log
```

### Issue: "Telegram notifications not working"

**Solution:**
1. Test Telegram integration:
```bash
source .env.automation
python3 scripts/telegram_notifier.py
```

2. Verify credentials:
```bash
echo $TELEGRAM_BOT_TOKEN
echo $TELEGRAM_CHAT_ID
```

3. Ensure you've started a chat with your bot

### Issue: "Articles not publishing"

**Solution:**
1. Check Gemini API key:
```bash
source .env.automation
echo $GEMINI_API_KEY
```

2. Verify GitHub token permissions

3. Run manual test:
```bash
bash scripts/run_automation.sh
```

4. Check logs for specific errors:
```bash
grep -i error logs/automation/latest.log
```

### Issue: "Supervisor not starting"

**Solution:**
1. Check supervisor service:
```bash
sudo systemctl status supervisor
```

2. Restart supervisor:
```bash
sudo systemctl restart supervisor
```

3. Reload configuration:
```bash
supervisorctl reread
supervisorctl update
```

---

## ⚙️ Advanced Configuration

### Adjust Quality Threshold

Edit `.env.automation`:
```bash
NEWS_BASE_QUALITY_SCORE=70  # Lower = more articles, Higher = fewer but better quality
```

### Change Target Articles

```bash
NEWS_TARGET_MIN_12H=12  # Minimum per 12 hours
NEWS_HARD_MAX_12H=16    # Maximum per 12 hours
```

### Modify RSS Sources

Edit `scripts/global-news.sources.json`:
```json
{
  "sourceUrls": [
    "https://www.who.int/rss-feeds/news-english.xml",
    "https://news.un.org/feed/subscribe/en/news/all/rss.xml",
    ...
  ]
}
```

### Change Automation Frequency

**For Supervisor:**
Edit the sleep duration in `/etc/supervisor/conf.d/news-automation.conf`:
```bash
# Change 3600 (1 hour) to desired seconds
command=/bin/bash -c 'source /app/.env.automation && while true; do /app/scripts/run_automation.sh; sleep 3600; done'
```

**For Cron:**
Edit crontab:
```bash
crontab -e

# Every 2 hours:
0 */2 * * * cd /home/.../nivaran-news-automation && bash scripts/run_automation.sh

# Every 30 minutes:
*/30 * * * * cd /home/.../nivaran-news-automation && bash scripts/run_automation.sh
```

---

## 🔒 Security Best Practices

1. **Never commit credentials:**
   - `.env.automation` is in `.gitignore`
   - Double-check before pushing

2. **Use strong passwords:**
   - Admin portal password should be 12+ characters
   - Mix uppercase, lowercase, numbers, symbols

3. **Restrict API permissions:**
   - GitHub token: Only `repo` scope
   - Gemini key: Consider usage limits

4. **Regular updates:**
   - Rotate tokens every 3-6 months
   - Update dependencies periodically

5. **Monitor logs:**
   - Review logs weekly for anomalies
   - Set up alerts for repeated failures

---

## 📈 Expected Results

### Normal Operation

**Per Hour:**
- 1 attempt to find and publish article
- 50-70% success rate (some hours may have no suitable candidates)

**Per Day:**
- 12-16 published articles
- 24 Telegram notifications (published + skipped)
- 24 log entries

**Per Week:**
- 84-112 published articles
- Consistent quality scores (70+)

### Performance Metrics

- **Execution Time**: 30-60 seconds per run
- **CPU Usage**: Low (only during execution)
- **Memory**: 200-300 MB during execution
- **Disk**: ~10 MB per article (text + image)
- **Bandwidth**: ~50-100 MB per day

---

## 🆘 Getting Help

### Common Commands Cheat Sheet

```bash
# Status
supervisorctl status news-automation

# Logs (real-time)
tail -f logs/automation/latest.log

# Logs (last 50 lines)
tail -50 logs/automation/latest.log

# Manual run
bash scripts/run_automation.sh

# Stop
supervisorctl stop news-automation

# Start
supervisorctl start news-automation

# Restart
supervisorctl restart news-automation

# Check environment
source .env.automation && env | grep -E 'GEMINI|TELEGRAM|GITHUB'

# Count articles
ls -1 src/blogs/global/*.mdx | wc -l

# View status file
cat logs/automation/status.json
```

### Support

For issues:
1. Check logs first
2. Review this guide
3. Test manual run
4. Contact: automation@nivaranfoundation.org

---

## 🎉 Success Checklist

- [ ] Server access configured
- [ ] All API keys obtained
- [ ] Repository cloned
- [ ] Environment file configured
- [ ] Dependencies installed
- [ ] Manual test successful
- [ ] Telegram notification received
- [ ] Automation service started
- [ ] Logs showing activity
- [ ] Articles publishing to website

Once all boxes are checked, your system is fully operational! 🚀

---

**System Version**: 1.0.0  
**Last Updated**: February 2026  
**Built for**: Nivaran Foundation
