# 🏠 Welcome to the Watson Wiki

**Watson** is a modular, high-performance system dashboard and widget suite designed for power users who value privacy, speed, and security. 

This wiki provides the comprehensive documentation required to configure Watson, integrate your cloud services, and understand the security protocols protecting your data.



---

## 🚀 Getting Started

If you are new to Watson, follow these steps to get your dashboard up and running:

1. **[[Installation]]**: How to build Watson from source or install via package managers.
2. **[[Core Configuration]]**: Understanding the `config.toml` and widget layout.
3. **[[Authentication]]**: Using the `watson auth` command to manage your credentials.

---

## ☁️ Supported Calendar Services

Watson provides a unified interface for multiple calendar providers. Click a service below to view specific setup instructions:

| Service | Status | Auth Method |
| :--- | :--- | :--- |
| **[[iCloud Setup]]** | ✅ Stable | App-Specific Password |
| **[[Google Setup]]** | ⚠️ Pending Verification | OAuth 2.0 |
| **Microsoft Outlook** | 📅 Planned | — |

---

## 🔒 Security & Privacy

Security is the core of Watson’s architecture. Watson is designed to be **local-first**, meaning your credentials never leave your machine and are never stored in plain text.

* **[[Security Model]]**: A deep dive into **XChaCha20-Poly1305** and our encryption implementation.
* **[[Credential Management]]**: How the master key system allows for unattended background refreshes without relying on OS-specific keyrings.
* **[[Data Privacy]]**: We do not track you. Watson connects directly to your providers; no telemetry or data is ever sent to external servers.

---

## 🛠 Developer & Contributor Resources

Watson is an open-source project. We welcome contributions, from bug reports to new feature implementations.

* **[[Architecture Overview]]**: How the Rust backend and GTK4/Cairo frontend interact.
* **[[Adding a New Service]]**: A guide to implementing the `CalDav` or `OAuth` traits for new providers.
* **[[CSS Theming]]**: Using GTK CSS to customize the look and feel of your calendar and dashboard.

---

> [!TIP]
> **Need Help?**
> If you encounter issues not covered in this wiki, please open an [Issue](https://github.com/your-username/watson/issues) or join our community discussions.

---

_Watson is an independent project and is not affiliated with Apple Inc. or Google LLC._