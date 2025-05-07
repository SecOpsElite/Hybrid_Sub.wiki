
# 📘 Hybrid_Sub Wiki

Welcome to the **Hybrid_Sub** wiki — your complete guide to mastering this powerful subdomain enumeration tool for bug bounty and red team operations.

---

## 📂 Table of Contents

1. [Overview](#overview)
2. [Installation Guide](#installation-guide)
   - [Windows](#windows)
   - [Linux (Ubuntu, Debian, Arch)](#linux)
   - [macOS](#macos)
3. [Usage Guide](#usage-guide)
4. [Plugin System](#plugin-system)
5. [Custom Configuration](#custom-configuration)
6. [Advanced Features](#advanced-features)
7. [Troubleshooting](#troubleshooting)
8. [Contribution Guide](#contribution-guide)

---

## 🔍 Overview

**Hybrid_Sub** is a hybrid Python + Go-based subdomain enumeration tool optimized for speed, extensibility, and real-world recon workflows. It integrates:
- Passive recon (Subfinder, assetfinder)
- Active brute-force (puredns, shuffledns)
- API plugins (Chaos, Shodan, SecurityTrails)
- DNS wildcard filtering (massdns integration)
- Custom plugins, resolvers, and wordlists

---

## 🛠 Installation Guide

### ✅ Windows

1. Install [Go](https://go.dev/dl/) and [Python 3.10+](https://python.org)
2. Clone the repo:
   ```powershell
   git clone https://github.com/SecOpsElite/Hybrid_Sub.git
   cd Hybrid_Sub
   ```
3. Run the installer:
   ```powershell
   python installers/first_run_installer.py
   ```
4. For MassDNS:
   ```powershell
   installers\setup_massdns_windows.bat
   ```

### ✅ Linux (Ubuntu/Debian)

```bash
sudo apt update && sudo apt install -y golang-go python3 python3-pip git wget unzip make
git clone https://github.com/SecOpsElite/Hybrid_Sub.git && cd Hybrid_Sub
python3 installers/first_run_installer.py
```

### ✅ Arch Linux

```bash
sudo pacman -Syu go python python-pip git unzip wget make
git clone https://github.com/SecOpsElite/Hybrid_Sub.git && cd Hybrid_Sub
python3 installers/first_run_installer.py
```

### ✅ macOS

```bash
brew install go python git wget make
git clone https://github.com/SecOpsElite/Hybrid_Sub.git && cd Hybrid_Sub
python3 installers/first_run_installer.py
```

---

## 🚀 Usage Guide

### Run the launcher
```bash
python hybrid_sub.py
```

Choose:
```
[1] Run Python Version
[2] Run Go Version
```

You’ll be prompted to enter a domain or a file of domains.

---

## 🔌 Plugin System

Plugins go in the `plugins/` folder. Each plugin must:
- Be a `.py` file
- Contain a `run(domain, api_key)` function

Configure plugin activation via `configs/plugin_config.json`:
```json
{
  "chaos_client_plugin": {
    "enabled": true,
    "api_key": "YOUR_API_KEY"
  }
}
```

---

## ⚙ Custom Configuration

| File                  | Purpose                             |
|-----------------------|-------------------------------------|
| `resolvers.txt`       | DNS resolvers for brute-force       |
| `dns.txt`             | Wordlist of subdomains              |
| `plugin_config.json`  | API plugin toggle + keys            |
| `hybrid_sub.py`       | Launcher script                     |

---

## ⚡ Advanced Features

- `--trusted-only` mode with puredns for clean results
- Wildcard filtering using `--wildcard-batch`
- Threads and concurrency control
- Plugin-based extensibility
- Windows `.bat` setup support for massdns

---

## 🧯 Troubleshooting

| Problem                              | Solution                                 |
|--------------------------------------|------------------------------------------|
| `massdns not found`                 | Run `setup_massdns_windows.bat` or install manually |
| Plugin not found or import error     | Ensure plugins/ folder exists & named correctly |
| API key rejected (400 error)         | Check plugin_config.json validity        |

---

## 🤝 Contribution Guide

1. Fork the repo
2. Create a new branch
3. Add feature or fix
4. Submit a PR with a detailed description

---

Need help? Open an [issue](https://github.com/SecOpsElite/Hybrid_Sub/issues) or tag `@SecOpsElite`.

