# ⚙️ Configuration

This page explains how to configure **PikaOS Server**.

PikaOS Server uses a simple Python configuration file and optional environment variables.  
Defaults are safe and local-first.

---

## 📁 Configuration Files

### `configfile.py`
Main configuration file for PikaOS Server.

This file controls:
- host & port
- authentication
- AI features
- logging
- experimental features

Edit this file to change how the server behaves.

---

### `.env` (Optional)
Used **only** for user-provided secrets.

Currently supported:
- `GROQ_API_KEY` (for optional AI features)

> `.env` is a template for users.  
> It should **never** be committed to GitHub.

---

## 🌐 Server Settings

Located in `configfile.py`:

```python
HOST = "127.0.0.1"
PORT = 8000
DEBUG = False
```

### Host binding
- `127.0.0.1` → local only (recommended)
- `0.0.0.0` → network / public access

When using `0.0.0.0`, a warning will be shown:
> *“Chill bro 😅 — this is not 100% secure.”*

---

## 🔐 Authentication

```python
AUTH_ENABLED = True
AUTH_PROVIDER = "pikalogin"
PIKA_LOGIN_URL = "https://zekecologin.dpdns.org"
```

- Authentication is required by default
- Uses **PikaLogin**, a self-hosted auth service
- Designed for trusted environments
- Not enterprise-grade authentication

Authentication exists to prevent **accidental exposure**, not advanced attacks.

---

## 🤖 AI Configuration (Optional)

AI features are disabled by default.

```python
AI_ENABLED = False
AI_MODEL = "gpt-oss"
AI_COOLDOWN_SECONDS = 15
```

To enable AI:
1. Set `AI_ENABLED = True`
2. Create a `.env` file
3. Add your Groq API key:
   ```env
   GROQ_API_KEY=your_api_key_here
   ```

Notes:
- AI runs server-side only
- Rate-limited
- Depends on third-party availability

---

## 📜 Logging

```python
LOGGING_ENABLED = True
LOG_LEVEL = "INFO"
LOG_FILE = None
```

- Logs are shown in the console by default
- File logging can be enabled later
- Log levels: `DEBUG`, `INFO`, `WARNING`, `ERROR`

---

## 🚨 Public Access Warning

```python
SHOW_PUBLIC_WARNING = True
```

If enabled, a warning appears when public/network access is configured.

This is intended to:
- reduce accidental exposure
- remind users of risk
- set expectations

---

## 🧪 Experimental Features

```python
ENABLE_TRAFFIC_DETECTION = False
ENABLE_DDOS_MITIGATION = False
```

These features are:
- experimental
- incomplete
- subject to change

“Coming soon™” may mean later — or never 😅

---

## ⚠️ Security Notes

- No security audit has been performed
- Defaults are local-only
- Public exposure is user-controlled
- Security is the responsibility of the operator

For more details, see [[Security Notes]].

---

## 🧠 Tips

- Start with defaults
- Change one setting at a time
- Restart the server after editing config
- Avoid public exposure unless necessary

---

## ➡️ Related Pages

- [[Getting Started]]
- [[Dashboard Overview]]
- [[Security Notes]]
- [[FAQ]]