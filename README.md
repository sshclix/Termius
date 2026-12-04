# Termius — Modern Cross-Platform SSH Client, SFTP Manager & Terminal Emulator


**Termius** is a fast, modern **SSH client, dual-pane SFTP file manager, and terminal emulator** built for DevOps engineers, system administrators, and cloud architects. Engineered with an intuitive tabbed workspace, **Mosh (Mobile Shell)** support for unstable networks, and **end-to-end encrypted (`AES-256`)** vault synchronization, it streamlines managing Linux/Unix servers, network gear, and cloud infrastructure (`AWS`, `Azure`, `GCP`, `DigitalOcean`).

[Architecture](#workspace--connection-architecture) • [Core Capabilities](#core-capabilities--features) • [SSH Tunneling & SFTP](#port-forwarding--sftp-file-transfer) • [Keyboard Shortcuts](#essential-keyboard-shortcuts) • [Troubleshooting & FAQ](#troubleshooting--faq)

---

### Workspace & Connection Architecture

Termius combines a local hardware-accelerated terminal engine with an end-to-end encrypted credential vault and multi-hop SSH jump-host routing:

```text
[ Termius Desktop Client ]                            [ Target Infrastructure ]
  Tabbed Terminal + Dual-Pane SFTP                      Linux / BSD / Network Gear
       │                                                         │
       ├── 1. Zero-Knowledge Vault (AES-256 E2EE) ──────────────►│ Ed25519 / RSA / FIDO2 Keys
       ├── 2. Jump Host / Bastion Proxy Chaining ───────────────►│ Multi-Hop SSH Routing
       ├── 3. Resilient Shell Transport (SSH2 / Mosh / Serial) ◄►│ Interactive PTY Session
       ├── 4. Encrypted TCP Port Forwarding (Local/Remote/SOCKS)►│ Internal DBs & Web UIs
       └── 5. Side-by-Side SFTP Browser & Remote Editor ───────►│ Direct File Manipulation
```

---

### Core Capabilities & Features

* **Resilient Multi-Protocol Connectivity:** Full support for **SSH2**, **Mosh** (roaming & high-latency packet loss resilience), **Telnet**, and **Serial RS-232 / USB-UART** consoles.
* **Built-In Dual-Pane SFTP Client:** Drag-and-drop file transfers between local machines and remote servers with integrated syntax-highlighted remote file editing.
* **End-to-End Encrypted (`E2EE`) Vault:** Store hosts, SSH keys (`Ed25519`, `ECDSA`, `RSA`), certificates, and environment variables protected by client-side `AES-256` encryption.
* **Reusable Command Snippets & Automation:** Save complex shell one-liners, Docker/Kubernetes commands, and diagnostic scripts as executable **Snippets** and broadcast them across multiple open terminals simultaneously.
* **Smart Terminal & Autocomplete:** GPU-accelerated rendering with customizable color themes (`Dracula`, `Solarized`, `Monokai`), font ligatures, and intelligent CLI command history suggestions.
* **Cloud & Infrastructure Auto-Import:** Direct inventory sync with **AWS EC2**, **Microsoft Azure**, **Google Cloud (GCP)**, and **DigitalOcean** alongside native `.ssh/config` import.

---

### Port Forwarding & SFTP File Transfer

| Feature | Tunnel / Transfer Mode | Typical Engineering Use Case |
| :--- | :--- | :--- |
| **Local Forwarding (`-L`)** | `localhost:5432 -> remote-db:5432` | Securely connecting local GUI tools (`DBeaver`, `pgAdmin`) to firewalled remote databases. |
| **Remote Forwarding (`-R`)** | `remote:8080 -> localhost:3000` | Exposing local development webhooks or staging servers through a public bastion host. |
| **Dynamic SOCKS5 (`-D`)** | `localhost:1080 -> SSH Proxy` | Routing browser or CLI HTTP traffic through an encrypted remote jump server. |
| **Jump Host Chaining** | `Client -> Bastion -> Private Node` | Seamless single-click access to isolated private VPC instances without storing keys on bastions. |

---

### Essential Keyboard Shortcuts

| Shortcut (Windows / Linux) | Action |
| :--- | :--- |
| `Ctrl + Shift + T` | Open a new local terminal tab |
| `Ctrl + Shift + K` | Quick-connect launcher (fuzzy search hosts, snippets & tunnels) |
| `Ctrl + Shift + E` | Split current terminal pane vertically or horizontally |
| `Ctrl + Shift + S` | Open side-by-side **SFTP** file manager for the active host |
| `Ctrl + Tab` / `Ctrl + Shift + Tab` | Cycle between active SSH and SFTP tabs |

---

### Troubleshooting & FAQ

**How do I import existing OpenSSH keys and `~/.ssh/config` hosts into Termius?**
Open **Keychain / Hosts -> Import**, select your `~/.ssh/config` file or private key files (`id_ed25519`, `id_rsa`, `.pem`, `.ppk`), and Termius automatically converts PuTTY `.ppk` keys and maps host aliases and jump-host rules.

**How do I prevent idle SSH sessions from disconnecting behind corporate NAT or firewalls?**
Enable **SSH Keepalive** in the host or global settings (default interval `30–60 seconds`), or switch the connection protocol to **Mosh** for UDP-based roaming persistence across Wi-Fi/VPN drops.

**How do I deploy Termius silently on Windows 10 / 11 workstations?**
Run the standalone Windows installer with the silent flag:
```cmd
Termius.exe /S
```

---

> **Search Keywords & Related Topics:** `Termius` • `Termius SSH Client` • `Windows SSH Client` • `Dual-Pane SFTP Client` • `Mosh Terminal Windows` • `SSH Port Forwarding Tool` • `PuTTY Alternative Windows 11` • `DevOps Terminal Emulator` • `SSH Jump Host Manager` • `AWS EC2 SSH Client` • `Encrypted SSH Vault` • `Serial Terminal Windows`
