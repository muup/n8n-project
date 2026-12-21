<div align="center">

# ⚙️ n8n SHA/NHIF Claims Pre-Check Automation

**Self-hosted n8n workflow, SHA benefit rules reference, and step-by-step guide for automated healthcare claims auditing.**

![n8n](https://img.shields.io/badge/n8n-Automation-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-AI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![JSON](https://img.shields.io/badge/Rules-JSON-000000?style=flat-square&logo=json&logoColor=white)

</div>

Backend automation companion for pre-checking Kenyan **SHA (Social Health Authority)** hospital claims against facility-level rules, referral requirements, frequency caps, and pre-authorization codes using **n8n** and **Google Gemini AI**.

---

## 📁 Files

| File | Purpose |
| :--- | :--- |
| `sha_claims_workflow.json` | Importable n8n workflow (Webhook → Validation → Gemini Auditor → Alert / Mock Sheet Log) |
| `sha_rules.json` | Structured reference list of representative SHA benefit rules |
| `setup_guide.md` | Non-technical step-by-step guide covering setup, Gemini API key & 5 demo presets |
| `package.json` / `package-lock.json` | Local n8n project dependencies |

## 🚀 Quick Start

```bash
npm install
npx n8n start
```

1. Open `http://localhost:5678` in your browser.
2. Click **⋯ → Import from File** and select `sha_claims_workflow.json`.
3. Add your own Gemini API key in the **Gemini Auditor** HTTP Request node (never commit keys!).
4. Follow the full walkthrough and test the 5 demo scenarios in [setup_guide.md](./setup_guide.md).

## 🔗 Companion Visualizer

Pair this workflow with the interactive browser dashboard in **[muup/sha-sha](https://github.com/muup/sha-sha)**.
