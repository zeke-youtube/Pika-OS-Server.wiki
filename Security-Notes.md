# 🔐 Security Notes

This page documents the **security philosophy, limitations, and expectations** of **PikaOS Server**.

PikaOS Server is **experimental software**.  
It prioritizes **visibility and control**, not complete protection.

---

## ⚠️ Important Disclaimer

> **Security is the responsibility of the operator.**

PikaOS Server:
- has not been security audited
- is not production-hardened
- makes no guarantees about safety

If you expose it to a public network or the internet, you do so at your own risk.

---

## 🎯 Security Philosophy

PikaOS Server is built with these principles:

- Safe defaults (local-only by default)
- Explicit warnings for risky actions
- Transparency through logs and dashboards
- No hidden behavior

It does **not** attempt to silently protect or block everything.

---

## 🟢 Safe Defaults

By default:
- Server binds to `127.0.0.1`
- Dashboard is local-only
- AI features are disabled
- Authentication is enabled

These defaults are intentional.

---

## 🔴 Public / Internet Exposure

When configured to bind to:
```
0.0.0.0
```

The dashboard becomes accessible to other devices or the internet.

Before this happens, a warning is shown:
> *“Chill bro 😅 — this is not 100% secure.”*

This warning exists to prevent **accidental exposure**, not to guarantee safety.

---

## 🔐 Authentication Limitations

Authentication:
- is required by default
- reduces accidental access
- is designed for trusted environments

Authentication is **not**:
- enterprise-grade
- immune to attacks
- a replacement for firewalls

Use it as a **basic access control layer only**.

---

## 🌐 Network & DDoS

Current state:
- Traffic visibility: available
- Traffic anomaly detection: experimental / partial
- DDoS mitigation: **not implemented**

PikaOS Server does **not** claim to:
- block DDoS attacks
- stop brute force attempts
- filter malicious traffic automatically

---

## 🤖 AI Feature Security

AI features:
- are optional
- are disabled by default
- run server-side only
- require a user-provided API key

AI behavior depends on third-party services and may change or fail.

---

## 🧪 Experimental Features

Some features are marked as:
- experimental
- incomplete
- “coming soon™”

These features may:
- be inaccurate
- change behavior
- be removed entirely

Do not rely on experimental features for critical security decisions.

---

## 🚫 Out of Scope

The following are **out of scope** for security guarantees:

- User misconfiguration
- Public exposure without additional protection
- Third-party service failures
- Custom user modifications
- Plugins or extensions

---

## 🧠 Recommended Best Practices

If you care about security:

- Keep the server local whenever possible
- Use a firewall if exposing publicly
- Restrict network access
- Monitor logs regularly
- Do not rely on PikaOS Server as a security product

---

## 📄 Final Note

PikaOS Server is a tool for **learning, experimentation, and visibility**.

It is honest about what it does — and what it does not do.

---

## ➡️ Related Pages

- [[Authentication]]
- [[Configuration]]
- [[Network Dashboard]]
- [[Logs]]