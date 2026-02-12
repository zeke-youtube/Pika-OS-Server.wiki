# 📜 Logs

The **Logs** section provides visibility into what **PikaOS Server** is doing internally.

Logs are one of the most important tools in this project.  
They exist to help you **understand**, **debug**, and **trace activity**.

---

## 🎯 Purpose of Logs

Logs are used to:

- See what the server is doing
- Debug errors and misconfiguration
- Review access and authentication activity
- Correlate events with network behavior

Logs focus on **transparency**, not enforcement.

---

## 📂 Types of Logs

Depending on configuration and runtime state, PikaOS Server may generate:

### 🖥️ System Logs
- Server startup and shutdown
- Configuration loading
- Internal status messages
- Warnings and errors

---

### 🌐 Access Logs
- Incoming requests
- Request paths and methods
- Basic request metadata
- Access timing

These logs help you understand how the dashboard is being accessed.

---

### 🔐 Authentication Logs
- Login attempts
- Successful logins
- Failed authentication attempts
- Session-related events

Authentication logs exist to reduce **accidental exposure** and assist debugging.

---

### 🚨 Error Logs
- Unhandled exceptions
- Runtime errors
- Misconfiguration warnings

Errors are logged clearly so they can be fixed or investigated.

---

## 🔁 Real-Time Log Viewing

Logs are displayed **in real time** while the server is running.

This allows you to:
- see events as they happen
- quickly detect problems
- correlate logs with dashboard actions

Log order reflects execution order, not severity.

---

## 🌐 Relationship to Network Dashboard

Logs and the **Network Dashboard** are designed to work together.

Typical workflow:
1. Notice unusual traffic in the Network Dashboard
2. Open Logs
3. Identify requests or access patterns
4. Adjust configuration or investigate further

---

## ⚙️ Log Configuration

Logging behavior is controlled in `configfile.py`.

Example:
```python
LOGGING_ENABLED = True
LOG_LEVEL = "INFO"
LOG_FILE = None
```

### Log Levels
- `DEBUG` – very detailed output
- `INFO` – normal operation
- `WARNING` – potential issues
- `ERROR` – failures and crashes

---

## 🗄️ Log Storage

By default:
- Logs are printed to the console
- No persistent log storage is enabled

File logging may be added in the future.

---

## 🚫 What Logs Do NOT Do

Logs do **not**:
- block traffic
- prevent attacks
- enforce security rules
- replace a firewall or IDS

Logs are **observational**, not protective.

---

## 🧪 Experimental Status

- Log formats may change
- Log content may evolve
- Some events may not be logged yet

This is expected for an experimental project.

---

## 🧠 Best Practices

- Check logs first when something feels wrong
- Use `INFO` level for normal use
- Use `DEBUG` only when troubleshooting
- Avoid exposing logs publicly

---

## ➡️ Related Pages

- [[Dashboard Overview]]
- [[Network Dashboard]]
- [[Configuration]]
- [[Security Notes]]