# 🏠 PikaOS Server Wiki

Welcome to the **PikaOS Server Wiki**.

This wiki documents how PikaOS Server works, how to use it, and what to expect from an **experimental, self-hosted server dashboard**.

If you’re looking for source code, see the main repository README.

---

## 🚀 What is PikaOS Server?

**PikaOS Server** is an experimental server runtime and dashboard built by **Zeke**.

- Run one Python file
- Open a browser
- Manage services, logs, and network activity
- Optional AI features
- Self-hosted, indie-built, no Google OAuth 😅

It is designed for:
- learning
- experimentation
- small self-hosted setups

It is **not** designed to be enterprise-grade or production-hardened.

---

## ⚠️ Important Disclaimer

> PikaOS Server is experimental software.  
> **Security is the responsibility of the operator.**

If you expose it to the public internet, you do so at your own risk.

A warning will appear when public access is enabled:
> *“Chill bro 😅 — this is not 100% secure.”*

---

## 🧠 How It Works (High Level)

1. You run the Python server
2. A local web dashboard is started
3. You access it via your browser
4. Authentication is required
5. Features are managed through the UI

Default access is **local only**.

---

## 🌐 Local vs Public Access

### 🟢 Local (Recommended)
- `127.0.0.1`
- Only accessible on your machine
- Lowest risk

### 🔴 Public / Network Access
- `0.0.0.0`
- Accessible from your network or internet
- Shows a warning before enabling

Only enable public access if you understand the risks.

---

## 🔐 Authentication

PikaOS Server uses **PikaLogin**, a self-hosted authentication service.

- Login required to access the dashboard
- Designed for trusted environments
- Not enterprise-grade authentication

Authentication exists to **reduce accidental exposure**, not to provide bank-level security.

---

## 🤖 AI Features

AI features are **optional** and **disabled by default**.

- Powered by `gpt-oss` via Groq
- Server-side API calls only
- Rate-limited
- Availability depends on third-party services

AI may be unavailable at any time.

---

## 📜 Logs & Monitoring

The dashboard includes:
- system logs
- access logs
- network activity views

These features focus on **visibility**, not automatic protection.

---

## 🚨 DDoS & Traffic Anomalies

- Traffic anomaly detection: planned / partial
- DDoS mitigation: **coming soon™**

PikaOS Server currently focuses on **making problems visible**, not blocking attacks.

---

## 🛠️ Tech Stack

- Python backend
- Web-based dashboard (HTML / JS)
- Optional AI via Groq (gpt-oss)
- Self-hosted authentication
- Cloudflare-hosted auth service

---

## 🗺️ Wiki Pages

Planned / available pages:

- Getting Started
- Configuration
- Dashboard Overview
- Authentication
- AI Features
- Security Notes
- FAQ

(Some pages may be empty. That’s normal.)

---

## 👤 Maintainer

Maintained by **Zeke**  
Solo developer. Experimental systems. Indie mindset.

---

## 📄 License

PikaOS Server is licensed under the **MIT License**.

---

If something here feels unfinished, that’s because it probably is 😅  
Welcome to an experimental project.