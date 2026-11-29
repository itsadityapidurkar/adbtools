# adbtools

[![PyPI version](https://img.shields.io/pypi/v/adbtools.svg)](https://pypi.org/project/adbtools/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)

Advanced, zero-config Android Debug Bridge (ADB) CLI suite for instant wireless debugging discovery, pairing, and connection management.

Works on **Linux**, **macOS**, and **Windows**.

---

## Features

- **Zero-Manual-Typing**: Discovers Android devices broadcasting on your local Wi-Fi network using mDNS (`_adb-tls-connect._tcp` and `_adb-tls-pairing._tcp`).
- **Interactive Menu**: Automatically lists available devices; select your target phone with a single keypress.
- **Smart Pairing Wizard**: Detects if your machine hasn't been paired yet and guides you through entering the 6-digit pairing code.
- **Cross-Platform**: Automatically locates the Android SDK `adb` binary across standard installation directories on Linux, macOS, and Windows.
- **Zero Heavy Dependencies**: Pure standard library implementation.

---

## Installation

### Via PyPI
```bash
pip install adbtools
```

Or using `pipx` (recommended on Linux distributions with PEP 668):
```bash
pipx install adbtools
```

---

## Usage

### 1. Interactive Auto-Connect (Default)
Simply run:
```bash
adbtools
```
*(You can also use the shorthand command `adb-wifi`)*

The tool will:
1. Scan for Android devices with Wireless Debugging enabled on your Wi-Fi.
2. Present a menu of discovered phones.
3. Attempt instant connection.
4. If not paired yet, it automatically opens the pairing wizard and connects after you enter the 6-digit code.

---

### 2. Subcommands

- **Scan for broadcasting devices**:
  ```bash
  adbtools scan
  ```

- **Show connected devices**:
  ```bash
  adbtools status
  ```

- **Switch USB-connected phone to Wi-Fi mode**:
  ```bash
  adbtools tcpip
  ```

- **Pair directly**:
  ```bash
  adbtools pair 192.168.1.50:41235 123456
  ```

- **Connect directly**:
  ```bash
  adbtools connect 192.168.1.50:38421
  ```

---

## Prerequisites (On Your Android Phone)

1. Connect your phone to the same Wi-Fi network as your computer.
2. Enable Developer Options:
   - Go to **Settings** -> **About Phone** -> Tap **Build Number** 7 times.
3. Open **Developer Options**:
   - Turn ON **Wireless debugging**.
   - For first-time pairing, tap on **Pair device with pairing code**.

---

## License

MIT License. Copyright (c) 2026 Aditya Pidurkar.
