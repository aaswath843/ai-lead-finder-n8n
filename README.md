# AI Lead Finder Agent ($0 n8n Workflow)

An automated AI lead generation pipeline built with self-hosted **n8n** that finds local businesses on Google Maps, evaluates and scores each prospect using an LLM, logs high-fit leads into Google Sheets, and prepares personalized outreach drafts in Gmail.

![AI Lead Finder Workflow](workflow.png)

## How It Works
`Form Trigger` → `Apify Google Maps API` → `LLM Chain (Groq/Gemini) + Structured Output Parser` → `Score Filter (≥ 7)` → `Google Sheets CRM` → `Gmail Drafts`

1. **Form Trigger:** Accepts a target `Business Type` and `City`.
2. **HTTP Request (Apify):** Scrapes live Google Maps business listings (name, category, phone, website, rating, reviews).
3. **AI Qualification (`Basic LLM Chain`):** Scores each business from `1–10` based on website and review gaps, using a **Structured Output Parser** to enforce clean JSON fields (`lead_score`, `why_they_need_us`, `email_subject`, `draft_email`).
4. **Filter Node:** Automatically drops low-fit prospects scoring under `7`.
5. **Google Sheets:** Appends qualified leads into an 8-column CRM tracker.
6. **Gmail:** Saves a customized outreach email in **Drafts** for human review before sending.

## Tech Stack ($0 Monthly Cost)
- **Orchestration:** Self-hosted n8n (Docker)
- **Live Data:** Apify Google Places Crawler API
- **LLM:** Groq Chat Model (or Google Gemini) + Structured Output Parser
- **CRM & Outreach:** Google Sheets & Gmail (OAuth 2.0)

## Quick Setup
1. Download `ai-lead-finder-workflow.json` and import it into n8n (**Workflows** → **Import from File**).
2. In the **HTTP Request** node, set the URL to:
   `https://api.apify.com/v2/actors/compass~crawler-google-places/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN`
3. Connect your own **Groq** (or Gemini), **Google Sheets**, and **Gmail** credentials.
4. Create a Google Sheet with Row 1 headers:
   `Business Name` | `Category` | `Phone` | `Website` | `Rating` | `Lead Score` | `Why They Need Us` | `Draft Email`
5. Click **Execute**, fill out the form, and review your qualified leads and Gmail drafts.

## Key Engineering Fixes Included
- **Phone Number Sanitization:** Prefixed international `+91` phone numbers with a leading apostrophe (`'`) to prevent `#ERROR!` formula parsing issues in Google Sheets.
- **Rate-Limit Resilience:** Added `Retry On Fail` delays and decoupled the LLM node so you can swap freely between Gemini, Groq, or local Ollama models.
