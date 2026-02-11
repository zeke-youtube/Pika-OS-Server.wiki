# 🚀 Getting Started

This guide helps you get **PikaOS Server** running for the first time.

PikaOS Server is experimental, self-hosted software.  
If something feels unfinished — that’s normal 😅

---

## ✅ Requirements

Before you start, make sure you have:

- Python 3.9+ (recommended)
- A modern web browser
- A machine you control (local computer or server)

Optional:
- Internet access (only required for AI features or remote authentication)

---

## 📦 Installation

1. Clone or download the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/pikaos-server.git
   cd pikaos-server
   ```

2. (Optional) Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate
   ```

3. Install dependencies (if required):
   ```bash
   pip install -r requirements.txt
   ```

---

## ▶️ Starting the Server

Run the server with:
```bash
python server.py
```

If successful, the terminal will show that the dashboard is running.

---

## 🌐 Opening the Dashboard

Open your browser and go to:

```
http://localhost:8000
```

This is the **default and recommended** mode.

---

## 🔴 Public / Network Access (Optional)

To allow access from your network or the internet, bind the server to `0.0.0.0`.

⚠️ A warning will be shown before this is enabled:

> **Chill bro 😅**  
> You are about to expose this dashboard to the public internet.  
> This project is **not 100% secure**.

Only enable public access if you understand the risks.

---

## 🔐 Authentication

PikaOS Server requires login to access the dashboard.

- Authentication is handled by **PikaLogin**
- Designed for trusted environments
- Not enterprise-grade security

Authentication exists to prevent **accidental exposure**, not advanced attacks.

---

## 🤖 AI Features (Optional)

AI features are:

- Disabled by default
- Powered by `gpt-oss` via Groq
- Server-side only
- Rate-limited
- Dependent on third-party availability

AI may be unavailable at any time.

---

## 📜 Logs & Monitoring

Once logged in, you can view:

- System logs
- Access logs
- Network activity

These features focus on **visibility**, not automatic protection.

---

## 🧠 Common Issues

### ❓ The dashboard doesn’t load
- Make sure the server is running
- Check port `8000`
- Review terminal logs

### ❓ Can’t access from another device
- Public access may not be enabled
- Check firewall settings
- Verify the correct IP address

---

## ⚠️ Important Notes

- This project is experimental
- No security audit has been performed
- Do not expose publicly unless you accept the risk
- “Coming soon™” features may take time (or never arrive)

---

## ➡️ Next Steps

- [[Configuration]]
- [[Dashboard Overview]]
- [[Security Notes]]
- [[FAQ]]

---

Welcome to **PikaOS Server** 🚀  
Have fun, break things, and don’t deploy this to production 😅