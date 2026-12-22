# CIELIS-Connected Intelligence for Email, Links & Identity Security-
CIELIS is a website authenticity checker that helps identify suspicious websites and potentially malicious URLs using VirusTotal and Google Safe Browsing. Built with a browser extension and Python backend, it combines security intelligence to help users browse more safely.
# CIELIS 🛡️
### Connected Intelligence for Email, Links & Identity Security

<p align="center">
  **Your first line of defence against suspicious websites, phishing links, and digital threats.**
<p align="center">
  <img src="https://img.shields.io/badge/Status-Active_Development-success" alt="Status: Active Development">
  <img src="https://img.shields.io/badge/Version-1.0.0-blue" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/Python-3.9+-yellow" alt="Python 3.9+">
  <img src="https://img.shields.io/badge/Platform-Chrome_Extension-orange" alt="Chrome Extension">
  <img src="https://img.shields.io/badge/License-To_Be_Defined-lightgrey" alt="License To Be Defined">
</p>

---



## 📌 Overview

**CIELIS** is a browser-based website authenticity and security checker designed to help users identify potentially dangerous websites, suspicious links, and phishing attempts.

It combines website intelligence, domain information, security certificate checks, and external threat intelligence APIs to provide an understandable website safety assessment.

CIELIS uses a browser extension for the user interface and a local Python backend for live security analysis.

## ✨ Features

| Feature | Description |
|---|---|
| ⭐ Website Safety Rating | Provides a 1–5 star website safety assessment. |
| 🌐 Domain Intelligence | Checks domain information and website age. |
| 🔒 SSL/TLS Analysis | Checks website security certificates. |
| 🔍 DNS Lookup | Retrieves domain address information. |
| 🦠 VirusTotal Integration | Cross-references websites with VirusTotal threat intelligence. |
| 🛡️ Google Safe Browsing | Checks websites against Google's threat intelligence. |
| 🚨 URLhaus Integration | Checks known malware-hosting URLs. |
| 🎣 Phishing Detection | Uses phishing intelligence feeds. |
| 📧 Email Security | Examines email domain security configurations. |
| 🔐 Privacy Insights | Identifies cookies, trackers, and sensitive input fields. |
| 🚫 Custom Blocklist | Allows users to maintain their own blocklist. |

## 🖥️ How CIELIS Works

CIELIS consists of two primary components:

**1. Browser Extension**
- Displays website safety ratings.
- Shows security analysis and website information.
- Provides warnings for potentially dangerous websites.
- Presents privacy-related information.

**2. Python Backend**
- Performs live website checks.
- Communicates with external threat intelligence services.
- Processes API responses.
- Generates security signals and website ratings.

### Architecture

```text
              USER VISITS WEBSITE
                      |
                      v
             CIELIS BROWSER EXTENSION
                      |
                      v
               LOCAL PYTHON BACKEND
                 127.0.0.1:8787
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       DOMAIN       SSL/TLS      DNS
       CHECKS       CHECKS      LOOKUP
          |           |           |
          +-----------+-----------+
                      |
                      v
             THREAT INTELLIGENCE
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      VirusTotal  Google Safe   URLhaus
                    Browsing
                      |
                      v
              SECURITY ANALYSIS
                      |
                      v
              WEBSITE RISK SCORE
                      |
                      v
               RESULTS DISPLAYED
                IN EXTENSION
```

## 🔌 External API Integrations

CIELIS uses external services to improve website threat detection.

| Service | Purpose | Configuration |
|---|---|---|
| VirusTotal | Website and domain reputation | `VT_API_KEY` |
| Google Safe Browsing | Phishing and malware detection | `GSB_API_KEY` |
| URLhaus | Malware URL intelligence | `URLHAUS_AUTH_KEY` |
| OpenPhish | Phishing intelligence feed | Feed-based |

API availability depends on valid credentials, provider permissions, network connectivity, and usage limits.

## 🛠️ Technology Stack

| Technology | Usage |
|---|---|
| Python | Backend development |
| Flask | Local backend API |
| JavaScript | Browser extension functionality |
| HTML5 | Extension interface |
| CSS3 | UI and styling |
| Requests | External API communication |
| DNS libraries | Domain information |
| VirusTotal API v3 | Threat intelligence |
| Google Safe Browsing API | Website threat detection |

## 📂 Project Structure

```text
CIELIS/
│
├── extension/
│   ├── manifest.json
│   ├── popup.html
│   ├── popup.js
│   ├── popup.css
│   └── ...
│
├── backend/
│   ├── app.py
│   ├── checks.py
│   ├── requirements.txt
│   └── ...
│
├── data/
│
├── tests/
│
├── tools/
│
└── README.md
```

## 🚀 Installation & Setup

### Prerequisites

- Python 3.9 or newer
- Google Chrome, Edge, Opera, Brave, or another supported browser
- Git (optional)
- API keys for external scanning services

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd CIELIS
```

### 2. Set Up the Backend

```powershell
cd backend

py -m venv .venv

.venv\Scripts\activate

pip install -r requirements.txt
```

### 3. Configure API Keys

For Windows PowerShell:

```powershell
$env:VT_API_KEY="YOUR_VIRUSTOTAL_API_KEY"

$env:GSB_API_KEY="YOUR_GOOGLE_SAFE_BROWSING_API_KEY"

$env:URLHAUS_AUTH_KEY="YOUR_URLHAUS_AUTH_KEY"
```

Only configure the services you intend to use.

**Security:** Never commit API keys to GitHub. Use environment variables or a properly configured local `.env` file excluded through `.gitignore`.

### 4. Start the Backend

```powershell
python app.py
```

The backend runs locally at:

```text
http://127.0.0.1:8787
```

Verify backend health:

```text
http://127.0.0.1:8787/health
```

A successful response should contain:

```json
{
  "ok": true
}
```

### 5. Install the Browser Extension

1. Open `chrome://extensions`.
2. Enable Developer Mode.
3. Select **Load unpacked**.
4. Choose the `extension` folder.
5. Pin CIELIS to your browser toolbar.
6. Open CIELIS settings and test the backend connection.

## 🐛 Development Log & Bug Fixes

### Latest Update — December 22, 2026

<details>
<summary><strong>🐛 Fixed: VirusTotal API showing Unavailable</strong></summary>

**Problem:**

The VirusTotal integration displayed `Unavailable` in the CIELIS Live Scan interface, even though the API key was correctly configured.

**Initial Investigation:**

- Confirmed that the VirusTotal API key was detected by the backend.
- Verified that the backend health endpoint returned successfully.
- Tested the VirusTotal API directly through PowerShell.
- Confirmed successful API authentication and domain-report retrieval.

**Root Cause:**

The shared `_http_get()` helper in `checks.py` already passed a `headers` argument to `requests.get()`.

The VirusTotal function also passed its own `headers` argument through the helper.

This resulted in a Python exception:

```text
TypeError:
requests.get() got multiple values for keyword argument 'headers'
```

The exception was caught by the scanner, causing VirusTotal to appear unavailable.

**Solution:**

Updated only the `check_virustotal()` function to use direct `requests.get()` calls with the appropriate VirusTotal authentication headers.

```python
headers = {
    "x-apikey": key,
    "User-Agent": UA
}

r = requests.get(
    f"https://www.virustotal.com/api/v3/urls/{uid}",
    headers=headers,
    timeout=HTTP_TIMEOUT
)
```

**Result:**

- VirusTotal authentication verified.
- API communication verified independently.
- Duplicate-header conflict removed from the VirusTotal request path.
- VirusTotal integration working inside CIELIS.

**Important:** Google Safe Browsing was deliberately left untouched throughout this fix because its integration was already working.

</details>

### API Configuration Troubleshooting

Other setup issues resolved during development:

| Issue | Resolution |
|---|---|
| PowerShell API key syntax error | Removed whitespace after `=` and used quotation marks. |
| Invalid environment variable syntax | Corrected `VT\_API\_KEY` to `VT_API_KEY`. |
| Google Safe Browsing API restriction | Identified that Safe Browsing API needed to be allowed in the Google Cloud API key restrictions. |
| VirusTotal unavailable | Fixed duplicate `headers` argument in the HTTP request helper usage. |
| API configuration verification | Used the `/health` endpoint to confirm configured environment variables. |

## ✅ Current Development Status

| Component | Status |
|---|---|
| Python Backend | Working |
| Browser Extension | Installed and running |
| VirusTotal API | Fixed and working |
| Google Safe Browsing | Working; unchanged |
| URLhaus | Not configured |
| OpenPhish Feed | Working |
| Website Age Detection | Working |
| SSL/TLS Analysis | Working |
| DNS Lookup | Working |

## 🔮 Future Improvements

- [ ] Improve threat detection accuracy.
- [ ] Add detailed API error reporting.
- [ ] Improve website reputation scoring.
- [ ] Add more threat intelligence sources.
- [ ] Improve extension performance.
- [ ] Add automated backend testing.
- [ ] Improve scan result visualization.
- [ ] Add better historical scan reporting.
- [ ] Improve documentation and developer onboarding.

## 🔒 Security & Privacy

CIELIS is designed to run its checker locally.

- API keys should remain private.
- Do not commit credentials to public repositories.
- External scanning services may receive submitted URLs or domains.
- Review each provider's privacy policy and usage restrictions.
- Avoid submitting sensitive URLs containing private tokens or personal information.

**API Usage Notice:** External services may impose rate limits and restrictions on free API usage. In particular, VirusTotal's free public API is subject to its non-commercial usage terms.

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Test your implementation.
5. Submit a pull request.

Please avoid submitting API keys, passwords, or other sensitive information.

## 📜 License

License information will be added when the project license is finalized.

---

<p align="center">

**CIELIS — Making the web a safer place, one link at a time.** 🛡️

Built as a cybersecurity and browser-extension development project.

</p>
