# 🏠 PikaOS Server Wiki

Welcome to the **PikaOS Server Wiki**.

This wiki documents how PikaOS Server works, how to use it, and what to expect from an **experimental, self-hosted server dashboard**.

---

## 🚀 What is PikaOS Server?

**PikaOS Server** is an experimental server runtime and dashboard built by **Zeke**.

- Run one Python file
- Open a browser
- Manage services, logs, and network activity
- Optional AI features
- Self-hosted, indie-built

This project is designed for:
- learning
- experimentation
- small self-hosted setups

It is **not** enterprise software.

---

## ⚠️ Important Disclaimer

> PikaOS Server is experimental software.  
> **Security is the responsibility of the operator.**

If you expose it to the public internet, you do so at your own risk.

When public access is enabled, a warning is shown:
> *“Chill bro 😅 — this is not 100% secure.”*

---

## 🧠 How It Works

1. You run the Python server
2. A local web dashboard starts
3. You access it in your browser
4. Login is required
5. Features are managed through the UI

Default access is **local only**.

---

## 🌐 Local vs Public Access

### 🟢 Local (Recommended)
- `127.0.0.1`
- Only accessible on your machine

### 🔴 Public / Network
- `0.0.0.0`
- Accessible from other devices
- Warning shown before enabling

Only enable public access if you understand the risks.

---

## 🔐 Authentication

PikaOS Server uses **PikaLogin**, a self-hosted authentication system.

- Required to access the dashboard
- Designed for trusted environments
- Not enterprise-grade authentication

Authentication exists to reduce **accidental exposure**, not to block advanced attacks.

---

## 🤖 AI Features

AI features are:
- Optional
- Disabled by default
- Server-side only
- Rate-limited
- Dependent on third-party availability

AI may be unavailable at any time.

---

## 📜 Logs & Monitoring

The dashboard includes:
- system logs
- access logs
- network activity views

These features focus on **visibility**, not automatic protection.

---

## 🚨 Traffic & DDoS

- Traffic anomaly detection: planned / partial
- DDoS mitigation: **coming soon™**

PikaOS Server focuses on **showing problems**, not magically fixing them.

---

## 🛠️ Tech Stack

- Python backend
- Web dashboard (HTML / JS)
- Optional AI via Groq (gpt-oss)
- Self-hosted authentication
- Cloudflare-hosted auth service

---

## 📄 License

PikaOS Server is licensed under the **MIT License**.

---

Welcome to an experimental project 😅  
Expect bugs. Expect unfinished parts. Have fun.