# 🖥️ Dashboard Overview

The **PikaOS Server Dashboard** is the main interface for managing and observing your server.

It runs locally in your browser and is designed to be:
- simple
- modern
- transparent
- experimental

This page explains what each part of the dashboard does.

---

## 🌐 Accessing the Dashboard

After starting the server:

```
http://localhost:8000
```

This is the default and recommended way to access the dashboard.

If public/network access is enabled (`0.0.0.0`), the dashboard may be accessible from other devices.  
A warning will be shown before this mode is enabled.

---

## 🔐 Login Screen

Before accessing the dashboard, authentication is required.

- Uses **PikaLogin**
- Designed for trusted environments
- Prevents accidental exposure
- Not enterprise-grade security

Once authenticated, a session is created and you are redirected to the dashboard.

---

## 🧭 Dashboard Layout

The dashboard is divided into multiple sections.  
Exact layout may change as the project evolves.

---

## 📊 Overview Panel

The overview panel provides a quick snapshot of the system:

- Server status
- Uptime
- Active connections
- Basic activity indicators

This panel is informational only.

---

## 🌐 Network Dashboard

The network dashboard shows:

- Incoming and outgoing traffic
- Request activity
- Active connections
- Traffic patterns

This is intended for **visibility**, not automatic blocking.

---

## 🚨 Traffic & DDoS

- Traffic anomaly detection: experimental / partial
- DDoS mitigation: **coming soon™**

Currently, the dashboard focuses on **detecting and visualizing** abnormal traffic behavior.

It does **not** claim to stop attacks automatically.

---

## 📜 Logs

The logs section displays:

- System logs
- Access logs
- Authentication events
- Errors and warnings

Logs help you:
- understand what is happening
- debug issues
- review access activity

---

## 🤖 AI Panel (Optional)

If AI features are enabled:

- AI runs server-side only
- Powered by `gpt-oss` via Groq
- Rate-limited
- Disabled by default

AI features may include:
- log summaries
- basic analysis
- experimental suggestions

AI availability depends on third-party services.

---

## ⚙️ Settings

The settings area allows you to:

- view configuration status
- enable or disable optional features
- see warnings for unsafe configurations

Some changes may require restarting the server.

---

## ⚠️ Warnings & Notices

The dashboard may display warnings such as:

- Public access enabled
- Experimental features in use
- AI rate limits reached

Example warning:
> *“Chill bro 😅 — this is not 100% secure.”*

Warnings are informational and intentional.

---

## 🧪 Experimental Nature

The dashboard is:
- under active development
- subject to change
- not guaranteed to be stable

Features may be added, removed, or renamed.

---

## 🧠 Tips

- Use local mode whenever possible
- Check logs first when something feels wrong
- Don’t rely on the dashboard as a security firewall
- Expect unfinished features

---

## ➡️ Related Pages

- [[Configuration]]
- [[Security Notes]]
- [[Getting Started]]
- [[FAQ]]