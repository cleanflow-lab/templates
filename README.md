# CleanFlow Lab — Free n8n & AI Automation Templates

Welcome to the official open-source template library for **CleanFlow Lab**.  
Every workflow here is 100% free, stripped of credentials, and ready to import into your n8n instance in under 2 minutes.

---

## 📦 EP02: 10-Node AI Lead Enrichment Agent (n8n vs Make.com Benchmark)

- **Template File**: [`n8n_ai_lead_enrichment_benchmark.json`](./n8n_ai_lead_enrichment_benchmark.json)
- **Video Walkthrough**: [n8n vs Make.com in 2026: Real AI Workflow Cost & Speed Test](https://www.youtube.com/watch?v=T2rtQbfPxZ4) — Watch on **CleanFlow Lab (YouTube)**

### 📊 2026 Monthly Cost Crossover (10-Node AI Agent = ~20 Make Credits vs 1 n8n Execution)

| Monthly Volume | Make.com (Core / Pro) | n8n Cloud | Self-Hosted n8n (Hostinger KVM 2) |
| :--- | :--- | :--- | :--- |
| **500 leads** (10k credits) | **–.59** (Core) / –.82 (Pro) | €20–€24 (Starter) | ~.99–.99 *(2-yr promo)* |
| **2,500 leads** (50k credits) | **–** (Core 150k) / – (Pro) | **€20–€24** (Starter) | ~.99–.99 |
| **10,000 leads** (200k credits) | **–+** | **€50–€60** (Pro) | **~.99–.99** (Unlimited) |

### 🚀 Quick Import (2 Minutes)
1. Download [`n8n_ai_lead_enrichment_benchmark.json`](./n8n_ai_lead_enrichment_benchmark.json).
2. In n8n, create a new workflow → click `...` (top right) → **Import from File**.
3. Attach your OpenAI (or Anthropic/OpenRouter) credential to the AI nodes and replace placeholder Slack/Sheets credentials.
4. Send a `POST` request to the Webhook URL to test single-run latency or a 50-request concurrency burst.

---

## 📦 EP01: Daily Auto-Backup All n8n Workflows to GitHub

- **Template File**: [`n8n_auto_backup_to_github.json`](./n8n_auto_backup_to_github.json)
- **Video Walkthrough**: [n8n Cloud vs Hostinger vs Railway (2026 Real Cost & Setup Guide)](https://www.youtube.com/watch?v=k2TWJokPPe4) — Watch on **CleanFlow Lab (YouTube)**

### 📊 2026 n8n Hosting Cost Chart (Quick Reference)

| Hosting Option | 2026 Monthly Cost | Execution Limit | Best For |
| :--- | :--- | :--- | :--- |
| **n8n Cloud (Starter)** | €20–€24/mo (~$22–$26) | 2,500 executions/mo | Zero-maintenance beginners & quick OAuth |
| **n8n Cloud (Pro)** | €50–€60/mo (~$54–$65) | 10,000 executions/mo | Small teams needing managed cloud |
| **Railway (Hobby)** | ~$10–$15/mo (metered) | Unlimited executions | Devs who want fast Git/Docker deploys |
| **Hostinger VPS (KVM 2)** | ~$7.99–$8.99/mo *(24-mo promo)* | **Unlimited executions** (2 vCPU / 8 GB RAM) | Agencies, builders & high-frequency AI workflows |

> **Recommended Self-Hosted Setup**: [Hostinger VPS (KVM 2)](https://www.hostinger.com/vps-hosting) — flat-rate pricing with 8 GB RAM and 1-click n8n Docker template.  
> *(Disclosure: Links may be updated to affiliate links at no extra cost to you. Pricing reflects publicly available 2026 rates and may vary by region or promotion.)*

---

### ⚙️ How the Backup Workflow Works
1. **Daily Schedule Trigger** runs automatically at 2:00 AM.
2. **Get All Workflows** fetches every workflow JSON from your n8n instance via the official n8n API.
3. **Loop Over Workflows** processes them one by one to stay safely within GitHub API limits.
4. **Check If File Exists** inspects your private repo's `backups/` folder:
   - If the file exists → **Updates** it cleanly (preserving full Git commit history).
   - If it's a new workflow → **Creates** a new `.json` file.

### 🚀 2-Minute Setup Guide
1. Download [`n8n_auto_backup_to_github.json`](./n8n_auto_backup_to_github.json) from this repository.
2. In your n8n dashboard, create a new workflow → click the `...` menu (top right) → **Import from File**.
3. **Connect n8n API**:
   - Go to **Settings → n8n API** and create an API key.
   - Select it inside the `Get All Workflows` node.
4. **Connect GitHub**:
   - Create a **private GitHub repo** (e.g., `my-n8n-backups`) initialized with a README.
   - Create a GitHub Personal Access Token (`repo` scope) and add it as a GitHub credential in n8n.
   - Assign that credential to the 3 GitHub nodes (`Check If File Exists`, `Update Existing File`, `Create New File`).
5. **Set Your Repo Name**:
   - Open the `Prepare Backup Payload` (Code) node and replace `YOUR_GITHUB_USERNAME` and `YOUR_BACKUP_REPO` with your own values.
6. Click **Test Workflow**, verify your `backups/` folder on GitHub, and toggle **Active** ON.

---

## 🗺️ Coming Soon
- **EP03**: `AI Voice Agent with n8n + ElevenLabs + Twilio` (Full Workflow JSON)
