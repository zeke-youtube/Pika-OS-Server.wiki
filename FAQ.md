# ❓ FAQ (Frequently Asked Questions)

This page answers common questions about **PikaOS Server**.

If something feels unfinished or vague, that’s probably intentional 😅  
This is an experimental project.

---

## ❓ What is PikaOS Server?

**PikaOS Server** is an experimental, self-hosted server dashboard and runtime.

It lets you:
- run a Python server
- open a browser dashboard
- view logs and network activity
- experiment with optional AI features

It is built for learning and experimentation, not production use.

---

## ❓ Is PikaOS Server secure?

Short answer: **no guarantees**.

Long answer:
- No security audit
- Not production-hardened
- Safe defaults (local-only)
- Explicit warnings for risky actions

> **Security is the responsibility of the operator.**

See [[Security Notes]] for details.

---

## ❓ Can I expose it to the internet?

Yes, but **you must opt in**.

By default, the server binds to:
```
127.0.0.1
```

You can change it to:
```
0.0.0.0
```

When you do, a warning appears:
> *“Chill bro 😅 — this is not 100% secure.”*

Only expose it if you understand the risks.

---

## ❓ Does it have DDoS protection?

No.

Current status:
- Traffic visibility: yes
- Traffic anomaly detection: experimental
- DDoS mitigation: **not implemented**

PikaOS Server focuses on **visibility**, not automatic defense.

---

## ❓ Why does it say “coming soon™”?

Because some features are:
- planned
- experimental
- unfinished
- or may never be implemented

“Coming soon™” means **no promises**.

---

## ❓ Is AI required?

No.

AI features are:
- optional
- disabled by default
- user-controlled

The server works fine without AI.

---

## ❓ How do AI features work?

- AI runs server-side only
- Uses an external provider (Groq / `gpt-oss`)
- Requires a user-provided API key
- Rate-limited

See [[AI Features]] for details.

---

## ❓ Where do I put my API key?

In a local `.env` file:

```env
GROQ_API_KEY=your_api_key_here
```

- `.env` is user-side only
- Never commit `.env` to GitHub

---

## ❓ Does PikaOS Server store my data?

PikaOS Server:
- does not collect analytics
- does not phone home
- does not upload data automatically

Data handling depends on:
- your configuration
- enabled features
- third-party services (AI, auth)

---

## ❓ Why use authentication if it’s not “secure”?

Authentication exists to:
- prevent accidental access
- reduce exposure
- add a basic access layer

It is **not** enterprise-grade security.

See [[Authentication]] for details.

---

## ❓ Can I disable authentication?

Yes, but it is **not recommended**, especially if exposed publicly.

Disabling authentication increases risk.

---

## ❓ Is this an OS?

No.

Despite the name, **PikaOS Server is not a full operating system**.  
It is a server application with a web dashboard.

---

## ❓ Is this production-ready?

No.

This project is:
- experimental
- under active development
- subject to breaking changes

Do not rely on it for critical systems.

---

## ❓ Why is everything so “honest” in the docs?

Because pretending experimental software is “enterprise-grade” is worse 😅

This project prioritizes:
- transparency
- clear expectations
- no overpromising

---

## ❓ Where can I report bugs or issues?

- Use GitHub Issues
- Provide logs and steps to reproduce
- Be specific

Not all issues will be fixed.

---

## ➡️ Related Pages

- [[Getting Started]]
- [[Configuration]]
- [[Dashboard Overview]]
- [[Security Notes]]
- [[AI Features]]