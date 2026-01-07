# iCloud Setup

Watson connects to iCloud via the CalDAV protocol. For security, Apple requires the use of an **App-Specific Password**.

### 1. Generate an App-Specific Password
1. Sign in to [appleid.apple.com](https://appleid.apple.com).
2. Navigate to **Sign-In and Security** > **App-Specific Passwords**.
3. Click the **+** icon, enter a label (e.g., "Watson"), and click **Create**.
4. Copy the generated password.

### 2. Configure Watson
Run the Authentication TUI:
```bash
watson auth
```
* Select **Configure New Account** > **iCloud**.
* Enter your **Apple ID** and the **App-Specific Password**.
* Assign a label (e.g., "Personal") and save.

