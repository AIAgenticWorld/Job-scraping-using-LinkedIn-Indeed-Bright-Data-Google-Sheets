<img width="712" height="350" alt="image" src="https://github.com/user-attachments/assets/3d414d61-c531-4747-9e33-2b8cff35e5b0" />

# 🌐 Job Scraper Automation Workflow (LinkedIn + Indeed via Bright Data + Google Sheets Export)

## Overview

This **n8n** workflow automates the process of scraping job listings from **LinkedIn** and **Indeed** simultaneously, merges the results, and exports the combined data to **Google Sheets** for seamless job market analysis. It utilizes **Bright Data** for professional-grade web scraping, and integrates intelligent retry and monitoring mechanisms to ensure reliability.

---

## 🚀 Workflow Features

- **Dual Platform Scraping**  
  Simultaneously pulls job listings from both LinkedIn and Indeed using Bright Data APIs.
  
- **Real-Time Monitoring**  
  Polls scraping job status with retry logic to ensure completion before fetching data.

- **Smart Data Handling**  
  Merges datasets, removes duplicates, and formats results for clean export.

- **Google Sheets Integration**  
  Automatically appends results into a designated Google Sheet tab for analysis.

- **User Input Form**  
  Easily start workflows with a form including job title, location, and filters.

---

## 🧩 Workflow Components

| Step | Name | Type | Purpose |
|------|------|------|---------|
| 1 | 📝 Trigger Input Form | Form Trigger | Collects user search parameters |
| 2 | 🧠 Format Input for APIs | Code Node | Prepares API-specific payloads |
| 3 | 🚀 Start Indeed Scraping | HTTP Request (POST) | Triggers Indeed Bright Data dataset |
| 4 | 🚀 Start LinkedIn Scraping | HTTP Request (POST) | Triggers LinkedIn Bright Data dataset |
| 5–6 | 🔄 Check Status (Indeed & LinkedIn) | HTTP Request (GET) | Monitors scraping progress |
| 7 | ⏱️ Wait Nodes | Wait | Prevents API overloading during polling |
| 8–9 | ✅ Verify Completion | IF Condition | Ensures scraping finished |
| 10–11 | 📊 Validate Data | IF Condition | Confirms non-empty result sets |
| 12–13 | 📥 Fetch Data | HTTP Request (GET) | Downloads job listings |
| 14 | 🔗 Merge Results | Merge Node | Combines data from both platforms |
| 15 | 📊 Save to Google Sheet | Google Sheets | Exports merged dataset |

---

## 📥 Sample Output Fields

| Field | Description | Example |
|-------|-------------|---------|
| Job Title | Position title | "Senior Software Engineer" |
| Company Name | Hiring organization | "Tech Solutions Inc." |
| Location | Job location | "San Francisco, CA" |
| Job Detail | Full description | "We are seeking a senior developer..." |
| Apply Link | Direct application URL | `https://company.com/careers/123` |
| Salary | Compensation info | "$120,000 - $150,000" |
| Job Type | Employment type | "Full-time, Remote" |

---

## 🛠 Setup Instructions

### 1. **Import Workflow**
- Copy and paste the provided JSON into your **n8n** instance.

### 2. **Configure Bright Data API**
- Create an account at [Bright Data](https://brightdata.com/).
- Obtain your **API key** and enable the following dataset IDs:
  - Indeed: `gd_lpfll7v5hcqtkxl6l`
  - LinkedIn: `gd_l4dx9j9sscpvs7no2`

### 3. **Google Sheets Integration**
- Connect your Google account to n8n using **OAuth2**.
- Set the **Spreadsheet ID** and Sheet name (e.g., `"Compare"`).

### 4. **Customize the Input Form**
- Update the **Webhook ID** used for the input form in n8n.
- Required fields:
  - `Job Title`
  - `City`
  - `Country`
- Optional: `Job Type` (dropdown)

### 5. **Update Node References**
- Replace all placeholder values (IDs, keys, tokens) with your actual credentials and IDs.

### 6. **Test & Deploy**
- Trigger a test via the form.
- Check Google Sheets for appended job data.
- Activate the workflow and share the form URL.

---

## 🔐 Configuration Summary

| Service | Requirement |
|---------|-------------|
| Bright Data | API Key, Dataset IDs |
| Google Sheets | OAuth2 Credential |
| n8n | Active Instance with Webhook and HTTP nodes configured |

---

## 🧠 Use Cases

- **Job Seekers**: Daily job hunting and organized tracking
- **Recruiters**: Client searches, salary comparisons, and sourcing
- **HR Analysts**: Market trend and compensation research
- **Market Researchers**: Skill demand and geographic distribution studies

---

## 📌 Technical Notes

- **Polling Interval**: 60 seconds between status checks
- **Result Limit**: 2 job posts per platform per input
- **Retry Logic**: Loops until scraping is marked as `"ready"`
- **Country Support**: Adapts to regional Indeed domains
- **Export Format**: Clean and standardized for easy analysis

---

## 📄 License

MIT License

Copyright (c) 2025 


OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN  
THE SOFTWARE.
