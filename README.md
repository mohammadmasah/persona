# n8n Docker Setup


## Quick Start

**1. Clone or download the project**

```bash
git clone <repository-url>
cd <project-folder>
```

**2. Start n8n**

```bash
docker compose up -d
```

**3. Open in your browser**

```
http://localhost:5678
```

---

## File Structure

```
.
├── compose.yml       # Docker configuration
└── n8n-data/         # n8n persistent data (auto-created on first run)
```

> **Important:** The `n8n-data` folder stores all your workflows, credentials, and n8n settings. **Do not delete it** — make sure to back it up regularly.

---

## Useful Commands

| Command | Description |
|---------|-------------|
| `docker compose up -d` | Start in background |
| `docker compose down` | Stop the container |
| `docker compose logs -f n8n` | Follow live logs |
| `docker compose restart n8n` | Restart the container |

---

## Current Configuration

| Parameter | Value |
|-----------|-------|
| Port | `5678` |
| Container name | `persona_n8n` |
| Restart policy | `always` |
| `N8N_SECURE_COOKIE` | `false` (suitable for local development) |

> **Warning:** `N8N_SECURE_COOKIE=false` is only safe for local development. If you deploy to a public server, set this to `true`.

---

## Backup

To back up your data, simply copy the `n8n-data` folder:

```bash
cp -r ./n8n-data ./n8n-data-backup
```
