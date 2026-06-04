# 🐧 Ubuntu WSL2 Setup Guide (Windows 10/11)

A complete step-by-step guide to install **Ubuntu on Windows** using WSL2 (Windows Subsystem for Linux), move it to a custom drive, and use it as a daily development environment.

---

## 📋 Table of Contents

- [System Requirements](#-system-requirements)
- [Step 1 — Check Windows Version](#step-1--check-windows-version)
- [Step 2 — Enable Virtualization in BIOS](#step-2--enable-virtualization-in-bios)
- [Step 3 — Install WSL2 + Ubuntu](#step-3--install-wsl2--ubuntu)
- [Step 4 — First Time Ubuntu Setup](#step-4--first-time-ubuntu-setup)
- [Step 5 — Move Ubuntu to a Different Drive](#step-5--move-ubuntu-to-a-different-drive)
- [Step 6 — Update Ubuntu Packages](#step-6--update-ubuntu-packages)
- [Step 7 — Verify Everything](#step-7--verify-everything)
- [How to Open Ubuntu Daily](#-how-to-open-ubuntu-daily)
- [Accessing Files Between Windows & Ubuntu](#-accessing-files-between-windows--ubuntu)
- [Author](#-author)

---

## ✅ System Requirements

| Requirement | Minimum |
|-------------|---------|
| OS | Windows 10 version 21H2 (Build 19044) or higher |
| Processor | 64-bit with Virtualization support (Intel VT-x / AMD-V) |
| RAM | 4 GB minimum (8 GB recommended) |
| Storage | At least 10 GB free space |

> 💡 **Recommended:** Windows 10 22H2 (Build 19045) or Windows 11

---

## Step 1 — Check Windows Version

Before starting, verify your Windows version is compatible.

Press `Win + R`, type `winver`, and press **Enter**.

You will see a popup showing your Windows version. You need:
```
Version 22H2 (OS Build 19044 or higher)
```

If your version is lower, update Windows first via **Settings → Windows Update**.

---

## Step 2 — Enable Virtualization in BIOS

WSL2 requires hardware virtualization to be enabled in BIOS. Follow these steps:

### 2.1 — Check if Virtualization is Already Enabled

Open **Task Manager** → Click **Performance** tab → Click **CPU**.

Look at the bottom right for:
```
Virtualization: Enabled
```

- If it says **Enabled** → Skip to Step 3
- If it says **Disabled** → Follow the steps below

### 2.2 — Enable in BIOS (HP Laptop)

1. **Restart** your laptop
2. As soon as the laptop starts, press **`F10`** repeatedly (HP logo screen pe)
   - If `F10` doesn't work, try pressing **`Esc`** first, then select BIOS Setup
3. Inside BIOS, navigate to:
   ```
   Advanced → Device Configuration
   ```
4. Find the option:
   ```
   Virtualization Technology (VTx)
   ```
5. Change it to **Enabled**
6. Press **`F10`** to **Save and Exit**

> ⚠️ BIOS key may differ by laptop brand:
> | Brand | BIOS Key |
> |-------|----------|
> | HP | F10 |
> | Dell | F2 |
> | Lenovo | F1 or F2 |
> | Asus | F2 or Del |
> | Acer | F2 or Del |

7. After restart, go back to Task Manager → CPU → confirm **Virtualization: Enabled**

---

## Step 3 — Install WSL2 + Ubuntu

Open **PowerShell as Administrator**:
- Press `Win` key → search `PowerShell` → Right-click → **Run as Administrator**

Run this single command:

```powershell
wsl --install
```

This command will automatically:
- Enable the WSL feature in Windows
- Enable the Virtual Machine Platform
- Download and install WSL2
- Download and install Ubuntu (latest version)

> ⏳ This may take a few minutes depending on your internet speed.

When done, it will ask you to **restart your computer**. Restart it.

---

## Step 4 — First Time Ubuntu Setup

After restarting, **Ubuntu terminal will open automatically**.

If it doesn't open, go to **Start Menu** → search **Ubuntu** → open it.

### 4.1 — Create Your Linux Username and Password

Ubuntu will ask you to set a username and password:

```
Enter new UNIX username: taufik
Enter new password:
Retype new password:
```

> ⚠️ Important Notes:
> - This username and password is **separate from your Windows login**
> - While typing the password, **nothing will appear on screen** — that is normal, keep typing
> - Remember this password — you'll need it for `sudo` commands

### 4.2 — Platform Metrics (Optional)

Ubuntu may ask:
```
Would you like to opt-in to platform metrics collection? (Y/n):
```
You can type `n` and press Enter to skip, or `y` to allow. This is optional and doesn't affect functionality.

---

## Step 5 — Move Ubuntu to a Different Drive

By default, WSL2 installs Ubuntu on your **C: drive**. If your C: drive has limited space, it is recommended to move Ubuntu to your D: or E: drive.

> 💡 This step is especially important if your C: drive has less than 30–40 GB free space.

### 5.1 — Export Ubuntu as a Backup File

Open **PowerShell as Administrator** and run:

```powershell
wsl --export Ubuntu D:\ubuntu-backup.tar
```

This exports (saves) your entire Ubuntu installation into a `.tar` file on D: drive.

> ⏳ This may take 1–3 minutes.

### 5.2 — Unregister Ubuntu from C: Drive

```powershell
wsl --unregister Ubuntu
```

This removes Ubuntu from C: drive. Don't worry — your backup is safe in the `.tar` file.

### 5.3 — Create a Folder on D: Drive

```powershell
mkdir D:\WSL\Ubuntu
```

### 5.4 — Import Ubuntu into D: Drive

```powershell
wsl --import Ubuntu D:\WSL\Ubuntu D:\ubuntu-backup.tar --version 2
```

This re-installs Ubuntu but now on D: drive using WSL2.

### 5.5 — Set Default User

```powershell
ubuntu config --default-user taufik
```

> Replace `taufik` with the username you created in Step 4.

### 5.6 — Delete the Backup File (Cleanup)

```powershell
Remove-Item D:\ubuntu-backup.tar
```

---

## Step 6 — Update Ubuntu Packages

Open Ubuntu terminal and run:

```bash
sudo apt update && sudo apt upgrade -y
```

Enter your Linux password when prompted.

This will:
- `apt update` — Refresh the list of available packages
- `apt upgrade -y` — Install all available updates automatically

> ⏳ This may take a few minutes on first run.

---

## Step 7 — Verify Everything

### 7.1 — Check WSL Version

In PowerShell:

```powershell
wsl --list --verbose
```

Expected output:
```
  NAME      STATE           VERSION
* Ubuntu    Running         2
```

`VERSION 2` confirms WSL2 is working correctly.

### 7.2 — Check Ubuntu is on D: Drive

Open Ubuntu and run:

```bash
df -h
```

Look for the line with `/` (root). You should see your D: drive size (e.g., 932 GB or similar), which confirms Ubuntu is running from D: drive.

### 7.3 — Check Your Username

```bash
whoami
```

This should print your Linux username (e.g., `taufik`).

---

## 📂 How to Open Ubuntu Daily

You have 3 ways to open Ubuntu:

### Option 1 — Start Menu
Press `Win` key → Search **Ubuntu** → Open

### Option 2 — Windows Terminal (Recommended)
Press `Win` key → Search **Windows Terminal** → Open → Click the **`+`** dropdown at the top → Select **Ubuntu**

### Option 3 — From VS Code
Open VS Code → Press `` Ctrl + ` `` to open terminal → Type:
```bash
wsl
```
Now you're inside Ubuntu directly from VS Code.

---

## 🔄 Accessing Files Between Windows & Ubuntu

### Access Windows Files from Ubuntu

Your Windows drives are automatically mounted inside Ubuntu:

```bash
# Access C: drive
cd /mnt/c/

# Access D: drive
cd /mnt/d/

# Access your Windows Desktop
cd /mnt/c/Users/YourWindowsUsername/Desktop

# Access D: drive Laravel projects
cd /mnt/d/xampp/htdocs
```

### Access Ubuntu Files from Windows

Open **File Explorer** and type this in the address bar:

```
\\wsl$\Ubuntu\home\taufik
```

> Replace `taufik` with your Linux username.

You can also bookmark this location in File Explorer for quick access.

---

## 🧹 Useful WSL Commands (PowerShell)

```powershell
# Check WSL status
wsl --list --verbose

# Start Ubuntu
wsl -d Ubuntu

# Shut down all WSL instances
wsl --shutdown

# Update WSL itself
wsl --update

# Check WSL version
wsl --version
```

---

## 👤 Author

**Taufik Khatik**
- 🌐 Portfolio: [taufikkhatik.netlify.app](https://taufikkhatik.netlify.app)
- 🐙 GitHub: [github.com/taufik-khatik](https://github.com/taufik-khatik)

---

> ✅ After completing this guide, proceed to the [Docker Setup Guide](../docker-setup/README.md) to install Docker Desktop with WSL2 backend.
