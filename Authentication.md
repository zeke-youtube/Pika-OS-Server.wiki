# 🔐 Authentication

This page explains how authentication works in **PikaOS Server**.

Authentication exists to **reduce accidental exposure** of the dashboard.  
It is **not** designed to be enterprise-grade security.

---

## 🎯 Purpose

Authentication is used to:

- Prevent unauthenticated access to the dashboard
- Reduce accidental public exposure
- Add a basic access control layer

It is **not** intended to:
- Replace enterprise identity systems
- Guarantee protection against advanced attackers

---

## 🔑 Authentication Provider

PikaOS Server uses **PikaLogin**, a self-hosted authentication service.

- Self-hosted
- External to the main server
- Designed for trusted environments
- Lightweight and simple

The authentication service verifies identity and returns access to the dashboard.

---

## 🔁 Authentication Flow (High Level)

1. User opens the dashboard
2. User is redirected to **PikaLogin**
3. User authenticates
4. User is redirected back to the dashboard
5. A session is created

After authentication, the user can access dashboard features.

---

## 🔐 Session Behavior

- Sessions are created after successful login
- Sessions persist for the active browser session
- Logging out clears the session

Session handling is intentionally simple.

---

## 🌐 Local vs Public Access

### 🟢 Local Mode
- Running on `127.0.0.1`
- Authentication still required
- Lowest risk configuration

---

### 🔴 Public / Network Mode
- Running on `0.0.0.0`
- Authentication required
- Warning shown before enabling public access

> *“Chill bro 😅 — this is not 100% secure.”*

Public exposure is **always opt-in**.

---

## ⚙️ Configuration

Authentication settings are defined in `configfile.py`.

Example:
```python
AUTH_ENABLED = True
AUTH_PROVIDER = "pikalogin"
PIKA_LOGIN_URL = "https://zekecologin.dpdns.org"
```

Authentication can be disabled, but this is **not recommended**.

---

## ⚠️ Security Notes

- No security audit has been performed
- Authentication is not enterprise-grade
- Intended for trusted environments
- Does not prevent all attacks

Authentication is a **convenience and safety layer**, not a guarantee.

---

## 🚫 What Authentication Does NOT Do

Authentication does **not**:
- Block DDoS attacks
- Replace firewalls
- Enforce role-based access control
- Provide compliance guarantees

---

## 🧪 Experimental Status

- Authentication behavior may change
- Providers may be replaced or updated
- Flow may evolve over time

Expect breaking changes.

---

## 🧠 Best Practices

- Keep the server local when possible
- Enable public access only when necessary
- Use authentication alongside firewall rules
- Do not expose the dashboard unnecessarily

---

## ➡️ Related Pages

- [[Configuration]]
- [[Dashboard Overview]]
- [[Security Notes]]
- [[Getting Started]]