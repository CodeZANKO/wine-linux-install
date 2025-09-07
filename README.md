# wine-linux-install

````markdown
# Wine Installation on Linux

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Linux-green.svg)]
[![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg)]

This guide explains how to install **Wine** on Linux to run Windows applications.

---

## **Prerequisites**

- A Linux distribution (Debian/Ubuntu recommended)
- Internet connection
- Sudo privileges
- Basic terminal knowledge

---

## **1. Update your system**

Open a terminal and run:

```bash
sudo apt update && sudo apt upgrade -y
````

---

## **2. Enable 32-bit architecture** (required for 64-bit systems)

```bash
sudo dpkg --add-architecture i386
```

---

## **3. Add WineHQ repository** (Ubuntu/Debian)

```bash
sudo mkdir -pm755 /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/winehq-archive.key https://dl.winehq.org/wine-builds/winehq.key

sudo wget -NP /etc/apt/sources.list.d/ https://dl.winehq.org/wine-builds/ubuntu/dists/$(lsb_release -cs)/winehq-$(lsb_release -cs).sources
```

> Replace `$(lsb_release -cs)` with your Ubuntu version codename if needed (e.g., `focal`, `jammy`).

---

## **4. Install Wine**

Choose the version you prefer:

* **Stable version** (recommended for most users):

```bash
sudo apt update
sudo apt install --install-recommends winehq-stable
```

* **Development version** (latest features):

```bash
sudo apt install --install-recommends winehq-devel
```

* **Staging version** (testing/experimental):

```bash
sudo apt install --install-recommends winehq-staging
```

---

## **5. Verify installation**

```bash
wine --version
```

Expected output: `wine-8.0` (or your installed version).

---

## **6. Configure Wine**

```bash
winecfg
```

This sets up the Wine environment and lets you choose the Windows version to emulate.

---

## **7. Run a Windows program**

```bash
wine setup.exe
```

Replace `setup.exe` with the path to your Windows application.

---

## **Troubleshooting**

* **Missing libraries:** Run `sudo apt install -f` to fix dependencies.
* **Wine not found:** Ensure the Wine repository is correctly added.
* **32-bit apps not running:** Verify that `dpkg --print-foreign-architectures` includes `i386`.

---

## **Resources**

* [WineHQ Official Site](https://www.winehq.org/)
* [WineHQ Wiki](https://wiki.winehq.org/)

---

## **License**

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.


