# 🌐 Network Dashboard

The **Network Dashboard** provides visibility into network activity handled by **PikaOS Server**.

Its purpose is **observation**, not automatic protection.

This page explains what the network dashboard shows and what it does *not* do.

---

## 🎯 Purpose

The Network Dashboard is designed to:

- Show network activity in real time
- Help you understand traffic patterns
- Detect unusual or abnormal behavior
- Provide context when debugging issues

It is **not** a firewall or full security system.

---

## 📊 What You Can See

Depending on configuration and runtime state, the dashboard may display:

- Incoming request rate
- Outgoing traffic
- Active connections
- Connection sources
- Basic traffic statistics

All data shown is **informational**.

---

## 🔁 Real-Time Updates

Network data updates live while the server is running.

This allows you to:
- notice sudden spikes
- see active usage
- correlate traffic with logs

Update frequency may change as the project evolves.

---

## 🚨 Traffic Anomalies

PikaOS Server may attempt to highlight **unusual traffic patterns**, such as:

- sudden traffic spikes
- unexpected request bursts
- abnormal connection behavior

This is referred to as **traffic anomaly detection**.

> Detection ≠ protection

Alerts are informational and experimental.

---

## 🚫 DDoS Protection (Important)

- Automatic DDoS mitigation: **not implemented**
- Blocking traffic: **not implemented**

Current status:
- Detection: experimental / partial
- Mitigation: **coming soon™**

The Network Dashboard focuses on **making problems visible**, not silently handling them.

---

## 🌐 Local vs Public Traffic

### 🟢 Local Mode
When running on:
```
127.0.0.1
```

Network data reflects local access only.

---

### 🔴 Public / Network Mode
When bound to:
```
0.0.0.0
```

Network data may include:
- LAN traffic
- External connections
- Internet-facing requests

A warning is shown before enabling this mode:
> *“Chill bro 😅 — this is not 100% secure.”*

---

## 📜 Relationship to Logs

The Network Dashboard works best alongside the **Logs** section.

Typical workflow:
1. Notice traffic change in Network Dashboard
2. Check Logs for context
3. Investigate configuration or access source

---

## ⚙️ Configuration

Network-related settings are defined in `configfile.py`.

Example:
```python
ENABLE_TRAFFIC_DETECTION = False
ENABLE_DDOS_MITIGATION = False
```

These features are experimental and may change.

---

## ⚠️ Limitations

The Network Dashboard:
- does not block traffic
- does not prevent attacks
- does not replace a firewall
- does not guarantee accuracy

It exists to **inform**, not enforce.

---

## 🧪 Experimental Status

- Metrics may be incomplete
- Data accuracy may vary
- UI may change without notice

This is expected behavior for an experimental project.

---

## 🧠 Best Practices

- Use local mode whenever possible
- Treat network data as advisory
- Combine with firewall rules if exposed publicly
- Do not rely on the dashboard as your only security layer

---

## ➡️ Related Pages

- [[Dashboard Overview]]
- [[Logs]]
- [[Configuration]]
- [[Security Notes]]