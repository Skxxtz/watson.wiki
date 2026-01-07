# 📅 Calendar Widget

The Watson Calendar widget provides a high-performance, unified view of your schedule directly on your dashboard. It supports multiple cloud providers with a focus on non-blocking synchronization and hardened local security.

---

## ☁️ Supported Services

### iCloud
Watson connects to iCloud via the **CalDAV** protocol. To protect your primary Apple ID, Apple requires the use of an **App-Specific Password**.

#### 1. Generate an App-Specific Password
1. Sign in to [appleid.apple.com](https://appleid.apple.com).
2. Navigate to **Sign-In and Security** > **App-Specific Passwords**.
3. Click the **+** icon, enter a label (e.g., "Watson"), and click **Create**.
4. Copy the generated password.

#### 2. Configure Watson
Run the Authentication TUI in your terminal:
```bash
watson auth
```
* Select **Configure New Account** > **iCloud**.
* Enter your **Apple ID** and the **App-Specific Password** you just created.
* Assign a label (e.g., "Personal") and save.

---

### Google Calendar
*Status: Implementation complete. Currently pending Google Application Verification.*



Google integration uses **OAuth 2.0** for secure access, ensuring Watson never handles your actual Google password.

#### Configuration
1. Run `watson auth` and select **Google**.
2. A browser window will open automatically requesting access to your Google Calendar.
3. Once authorized, Watson will receive an access token and encrypt it immediately for local storage.

> [!NOTE]
> Until Google verification is finalized, this service is restricted. You may need to manually allow "unverified apps" in your Google Security settings to use this during the beta period.

---

# 🔒 Security Model

Watson adopts a **zero-trust** approach toward local plaintext storage. Instead of relying on system-specific keyrings which can vary between desktop environments (GNOME vs. KDE vs. Sway), Watson implements a portable, high-performance encryption layer.

---

## 🛠 Encryption Standard: XChaCha20-Poly1305

Watson utilizes **XChaCha20-Poly1305**, a modern AEAD (Authenticated Encryption with Associated Data) cipher.



* **Performance**: Exceptional speed in software-based implementations, ideal for low-latency widget refreshes.
* **Extended Nonce**: The 192-bit nonce makes Watson immune to nonce-reuse risks.
* **Integrity**: The Poly1305 MAC ensures that if your credential file is tampered with (e.g., bit-flipping), Watson will detect the corruption and refuse to decrypt.

---

## 🔑 Key Management

### The Master Key
Upon the first execution of `watson auth`, a cryptographically secure, 256-bit **Master Key** is generated. 
* **Storage**: Located in `~/.config/watson/` (or your OS equivalent).
* **Permissions**: Strictly set to `0600` (Owner Read/Write only).

### Why avoid OS Keyrings?
1. **Headless Compatibility**: Watson works over SSH or in window managers where a D-Bus secret service might not be running.
2. **Predictability**: Zero dependencies on `gnome-keyring` or `kwallet` ensures Watson behaves identically across all Linux distributions.

---

## 🔄 Authentication Flow

The following lifecycle occurs every time you add or access a service:

1. **Input**: You provide an App-Specific Password or OAuth Token.
2. **Encryption**: Watson generates a unique nonce, encrypts the data using the Master Key, and attaches the Poly1305 authentication tag.
3. **Storage**: The encrypted blob is saved to `credentials.json`.
4. **Retrieval**: At startup, Watson reads the Master Key, validates the blob's integrity, and decrypts the tokens directly into memory.

---

## ⚠️ Known Limitations

Watson protects **Data at Rest**, but users should be aware of standard local security boundaries:
* **Compromised Accounts**: If an attacker gains access to your logged-in user session, they can read the Master Key file.
* **Memory Forensics**: Decrypted tokens exist in volatile memory while the application is active.
* **Malware**: Root-level malware or keyloggers can bypass any local encryption.

> [!TIP]
> **Recommended**: Use **Full Disk Encryption (LUKS)** to provide a secondary layer of protection for your entire home directory.