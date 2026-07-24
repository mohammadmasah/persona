# 🚀 AI Persona Newsletter & Automation System (n8n Setup)

An automated AI-powered newsletter and user trial management system built using **n8n**, **Google Gemini AI**, and **Google Sheets**.

---

## 📌 Prerequisites & API Credentials Setup

Before starting the Docker containers, you must obtain the required API keys and configure OAuth access.

### 1. Google AI Studio (Gemini API Key)

Required for the LLM chain to process user preferences and generate personalized newsletters.

1. Go to [Google AI Studio API Keys](https://aistudio.google.com/api-keys).
2. Click **Create API key** (or select an existing Google Cloud project).
3. Copy the generated **API Key**.
4. In n8n, add a new credential of type **Google Gemini Chat Model** and paste your key.

---

### 2. Google Cloud Console (Google Sheets & Gmail OAuth2)

Required to read/write subscriber data from Google Sheets and send email newsletters via Gmail.

1. Go to [Google Cloud Console](https://console.cloud.google.com/).
2. Create a new project (e.g., `n8n-automation`).
3. Enable the following APIs under **APIs & Services > Library**:
   - **Google Sheets API**
   - **Gmail API**
   - **Google Drive API**
4. Configure the **OAuth consent screen**:
   - Set User Type to **External**.
   - Add your test email address under **Test users** (crucial for local testing).
5. Go to **Credentials > Create Credentials > OAuth client ID**:
   - Application type: **Web application**.
   - Name: `n8n Local`.
   - **Authorized redirect URIs**: Add your n8n OAuth callback URL:
     `http://localhost:5678/rest/oauth2-credential/callback`
6. Copy the **Client ID** and **Client Secret** into your n8n Google OAuth credentials.

> ⚠️ **Note on OAuth Expiration:** While in testing mode, Google OAuth tokens expire every **7 days**. If you receive an authentication error, reconnect the credential in n8n and click `Advanced > Go to n8n (unsafe)` during sign-in.

---

## ⚡ Quick Start

**1. Clone the repository**

```bash
git clone <repository-url>
cd <project-folder>
```

**2. Start n8n using Docker Compose**

```bash
docker compose up -d
```

**3. Access n8n Interface**

Open your browser and navigate to:

```
http://localhost:5678
```

---

## 📁 File Structure

```
.
├── n8n-data/               # Persistent n8n storage (credentials, execution logs)
├── workflows/              # Exported n8n workflow templates
│   └── gemini-chatbot.json # Core newsletter & subscription logic
├── .dockerignore           # Excluded files for Docker build context
├── .gitignore              # Files ignored by Git
├── compose.yaml            # Docker Compose setup
└── Dockerfile              # Custom Docker instructions
```

> 💡 **Important:** The `n8n-data` folder retains all system states. Do not delete it unless you want to reset your local n8n instance.

---

## ⚙️ Environment & Configuration

| Parameter | Value | Notes |
|---|---|---|
| Port | 5678 | Accessible via http://localhost:5678 |
| Container Name | persona_n8n | Avoids naming collisions |
| Restart Policy | always | Auto-restarts on server reboot |
| N8N_SECURE_COOKIE | false | Required for HTTP local environment |

> 🔒 **Security Notice:** Set `N8N_SECURE_COOKIE=true` if deploying to a public server with HTTPS.

---

## 🛠️ Useful Docker Commands

| Command | Description |
|---|---|
| `docker compose up -d` | Start containers in detached mode |
| `docker compose down` | Stop and remove running containers |
| `docker compose logs -f n8n` | View live execution logs |
| `docker compose restart n8n` | Restart the n8n service |

---

## 💾 Backup & Data Preservation

To back up your workflows and credentials folder safely, execute with elevated permissions:

```bash
sudo cp -r ./n8n-data ./n8n-data-backup
```
