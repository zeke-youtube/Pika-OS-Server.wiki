# 🤖 AI Features

This page explains how **AI features** work in **PikaOS Server**.

AI in PikaOS Server is:
- optional
- experimental
- disabled by default
- user-controlled

AI is meant to **assist**, not to automate or replace system management.

---

## 🎯 Purpose

AI features exist to:

- provide basic analysis
- summarize logs
- help interpret activity
- experiment with AI-assisted tooling

They are **not** required for normal operation.

---

## ⚙️ How AI Works (High Level)

When enabled:

1. The dashboard sends a request to the server
2. The server calls an external AI API
3. The response is returned to the dashboard
4. No AI logic runs in the browser

All AI calls are **server-side only**.

---

## 🔌 AI Provider

PikaOS Server currently supports:

- **Groq**
- Model: `gpt-oss`

AI functionality depends entirely on:
- the external provider
- network availability
- user-provided API keys

---

## 🔐 API Keys & `.env`

AI requires a user-provided API key.

Create a local `.env` file:
```env
GROQ_API_KEY=your_groq_api_key_here
```

Important notes:
- `.env` is user-side only
- `.env` should never be committed
- PikaOS Server does not store or transmit your API key except to the provider

If no API key is present, AI features remain disabled.

---

## 🧪 Experimental Status

AI features are:
- experimental
- subject to change
- not guaranteed to be accurate
- not guaranteed to be available

Behavior, output, and features may change at any time.

---

## ⏱️ Rate Limiting

AI calls are rate-limited to:
- avoid abuse
- protect free-tier usage
- prevent accidental loops

If the rate limit is reached, AI requests may be temporarily blocked.

---

## 🚫 What AI Does NOT Do

AI does **not**:
- control the server
- modify configuration automatically
- block traffic
- enforce security
- run without user interaction

AI output should always be reviewed by a human.

---

## ⚠️ Security & Privacy Notes

- AI requests may leave your machine
- Data sent to AI depends on the provider
- Do not send sensitive secrets to AI
- Output may be incorrect or misleading

AI is a **tool**, not an authority.

---

## 🧠 Best Practices

- Enable AI only when needed
- Use AI for insights, not decisions
- Keep AI disabled on exposed/public systems
- Never trust AI output blindly

---

## 📄 Disclaimer

AI features are provided **as-is**, without warranty.

By enabling AI, you acknowledge:
- reliance on third-party services
- experimental behavior
- potential inaccuracies

---

## ➡️ Related Pages

- [[Configuration]]
- [[Dashboard Overview]]
- [[Logs]]
- [[Security Notes]]