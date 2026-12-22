# Pendora <img src="assets/logo.svg" width="34" height="34" alt="Pendora" style="vertical-align: middle;" />

> ⚠️ **Beta Branch Disclaimer**
> The `beta` branch is unstable and will receive potentially unstable and script-breaking updates without notice. For stable releases, see the [Releases page](https://github.com/sec-moose/pendora/releases) or the `master` branch.

🌐 **Official Website**: [https://pendora.tech](https://pendora.tech) &nbsp;|&nbsp; ❓ **FAQ**: [https://pendora.tech/#faq](https://pendora.tech/#faq)

[![Website](https://img.shields.io/badge/Website-pendora.tech-51A2DA?style=flat-square&logo=firefox&logoColor=white)](https://pendora.tech/)
[![FAQ](https://img.shields.io/badge/FAQ-pendora.tech%2F%23faq-blue?style=flat-square)](https://pendora.tech/#faq)
[![Fedora](https://img.shields.io/badge/Fedora-51A2DA?style=flat-square&logo=fedora&logoColor=white)](https://fedoraproject.org/)
[![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)
[![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white)](https://www.lua.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![QEMU/KVM](https://img.shields.io/badge/QEMU%2FKVM-FF6600?style=flat-square&logo=qemu&logoColor=white)](https://www.qemu.org/)
[![Kali Tools](https://img.shields.io/badge/Kali%20Tools-557C94?style=flat-square&logo=kalilinux&logoColor=white)](https://www.kali.org/tools/)
[![Sway](https://img.shields.io/badge/Sway-000000?style=flat-square&logo=sway&logoColor=white)](https://swaywm.org/)
[![Status](https://img.shields.io/badge/Status-Beta-orange?style=flat-square)](https://github.com/sec-moose/pendora)
[![Repo Size](https://img.shields.io/github/repo-size/sec-moose/pendora?style=flat-square)](https://github.com/sec-moose/pendora)

> 🚀 **Project Status: Beta Stage**  
> Pendora has officially advanced to **Beta**. Core deployment profiles (Basic GNOME Pentest, Sway Dynamic Desktop, and Full End-to-End Installation) have been verified on Fedora Workstation VMs. **New in v0.4.0-beta — Server Minimal two-phase install**: `./install.sh --server` provisions a bootable Sway + Noctalia desktop with the greetd display manager on headless Fedora Server bases (phase 2: `./install.sh --all` for the pentest toolkit); currently dry-run verified, live validation in progress. **New in v0.6.0-beta — Forensics/RE expansion & opt-in community tier**: 22 forensics/RE packages in `pkg-lists/30-forensics.list` plus `./install.sh --community` (opt-in, sha256-verified upstream installs: zsteg, Ghidra — see [Usage Instructions → 8](#8-community-opt-in-tier---community---new)). Continuous testing is actively underway to further test tools, upstream suites, container interactions, and virtualization environments.

> ⚠️ **Disclaimer & Notice**  
> * **AI-Assisted Development**: Artificial intelligence (AI) has been utilized for parts of this project, including code generation, deployment scripts, configuration templates, and documentation.  
> * **Third-Party & Vendor Scripts**: Certain upstream modules fetch and execute installation scripts directly from official vendor sources (notably SysReptor's installer at [`https://docs.sysreptor.com/install.sh`](https://docs.sysreptor.com/install.sh)). Users are strongly encouraged to inspect and read through all scripts thoroughly before executing them.  
> * **Use Entirely at Your Own Risk**: This project is provided "as is" without warranty of any kind. The creator assumes no responsibility or liability for third-party scripts, remote downloads, system misconfigurations, or data loss resulting from the use of this repository. By using, cloning, or running this project, you explicitly acknowledge and accept this.
**Pendora** ([pendora.tech](https://pendora.tech)) is a modular installation framework and configuration template designed to transform a standard **Fedora Linux** installation into a penetration testing and security assessment virtual machine.

It brings the toolset, workflows, and aesthetics of Kali Linux to Fedora's modern ecosystem (Wayland, RPM/DNF, systemd) using a modular, human-editable list structure.

---

## Architecture

Pendora organizes tooling, services, and configuration into four dedicated tiers:

```
┌────────────────────────────────────────────────────────────────────────┐
│                                PENDORA                                 │
├───────────────────┬───────────────────┬────────────────┬───────────────┤
│ 1. Native DNF RPM │ 2. Pipx Isolated  │ 3. Containers  │ 4. Shell &    │
│    (pkg-lists/)   │    (pipx-lists/)  │    & Upstreams │    Look-&-Feel│
│                   │                   │   (upstreams/) │    (zsh/)     │
│ 150 Fedora pkgs   │ 12 Python tools   │ Portainer:9443 │ Zsh setup     │
│ Scanners, debug,  │ netexec, impacket │ SysReptor:8000 │ Completions   │
│ compilers, sniff  │ mitmproxy, sqlmap │ BloodHound:8080│ Aliases, hl   │
└───────────────────┴───────────────────┴────────────────┴───────────────┘
```

1. **Native Fedora RPMs (`pkg-lists/`)**: 150 packages verified directly against official Fedora repositories covering base compilers, networking, sniffers, web discovery, reversing, forensics, and the Sway desktop runtime.
2. **Pipx Isolated Python Tools (`pipx-lists/`)**: Offensive Python utilities requiring isolated environments to prevent library conflicts with system Python (`netexec`, `impacket`, `certipy-ad`, `bloodhound-ce`, `enum4linux-ng`, `updog`, `sqlmap`, etc.).
3. **Standalone Upstreams & Containers (`upstreams/`)**: Vendor installers, git clones, and Docker containers for enterprise suites (`metasploit`, `burpsuite`, `seclists`, `evil-winrm`, `zap`, `hack-font`, `rustscan`, `naabu`, `kerbrute`, `portainer`, `sysreptor`, `bloodhound`, `devtunnel`, `responder`).
4. **Interactive Shell Environment (`zsh/`)**: Interactive Zsh configuration with autosuggestions, syntax highlighting, and pentesting aliases.

> 📖 **Reference & Roadmap**: For common startup commands, usage examples, keybindings, and dashboard URLs for every tool, see the [Tool Reference Guide](assets/TOOL_REFERENCE.md). For common questions and answers, check the [Official FAQ](https://pendora.tech/#faq). To track upcoming features, tool additions, and planned upgrades, see [TODO.md](TODO.md).
---

## Desktop Choice: Retain GNOME or Deploy Sway
Pendora provides full flexibility over your graphical environment. You can choose whether you want a headless/GNOME-compatible pentest environment or the full dynamic tiling desktop experience:

> 🔄 **Switch Between GNOME & Sway at Login**:  
> Installing Sway does not remove or alter your GNOME desktop. You can seamlessly switch between **GNOME** and **Sway** at any time on the login screen (GDM): click your username, select the gear icon (⚙️) in the bottom-right corner, and select your desired session before entering your password.
> 💡 **Testing Status & Recommendations:**  
> * **Tested & Verified — Full Installation (`./install.sh --all` / `--all --yes`)**: End-to-end single-pass deployment verifying all native security packages (00–70), Pipx tools, Upstream suites, Docker containers, and the Sway tiling desktop environment.
> * **Tested & Verified — Sway Dynamic Desktop (`./install.sh --sway`)**: Deploys the lightweight Sway tiling compositor, Noctalia desktop shell, Hack Nerd Font, focus-based window opacity, crisp 1080p display rendering, automatic GNOME keyboard layout inheritance, and bidirectional SPICE host/guest clipboard sharing. The Sway package stack is 100% native Fedora RPMs (zero COPR repositories required); the Hack Nerd Font is installed from the official Nerd Fonts GitHub release (same as the main branch).
> * **Tested & Verified — Basic Pentest Setup (`./install.sh --basic`)**: Keeps your default Fedora GNOME desktop intact while deploying all pentest CLI tools, Pipx tools, Docker container suites, Zsh, Neovim, and Alacritty.

| Mode | Flag | Validation Status | Included Components |
|---|---|---|---|
| **Full Desktop** | `--all` (`-a`) | **Tested & Verified** | Single-pass combination of everything in Basic **plus** Sway desktop stack (`70-sway.list`, Sway/Noctalia dotfiles, screensharing portal services). |
| **Sway Desktop** | `--sway` (`-W`) | **Tested & Verified** | Installs `00-base.list` + `70-sway.list`, sets the hostname to `pendora`, sets up screensharing user unit, deploys Sway & Noctalia configuration (Pendora theme), focus opacity daemon, GNOME keyboard auto-sync, Zsh, Neovim, Alacritty, fastfetch (Pendora shield), and custom wallpapers. |
| **Server Minimal (Phase 1)** | `--server` (`-S`) | **Dry-Run Verified** | Everything in Sway Desktop plus Fedora Server minimal bring-up: display manager (greetd + Noctalia greeter, `tuigreet` fallback), VM guest fixes (`WLR_NO_HARDWARE_CURSORS`, `spice-vdagentd`), and session-runtime parity packages. Pentest tools deliberately deferred to `--all` (phase 2). |
| **Basic Pentest** | `--basic` (`-b`) | **Tested & Verified** | Retains existing GNOME desktop. Deploys all pentest packages (00–60), Pipx tools, Docker container suites, Kali Zsh prompt, Alacritty, Neovim/LazyVim, fastfetch (Pendora shield), hostname, and wallpapers. **Zero desktop/window manager changes.** |

<p align="center">
  <b>Sway Dynamic Tiling Desktop Environment (Noctalia Shell + Catppuccin Alacritty + Focus Opacity)</b><br/>
  <img src="assets/Pendora-Sway.png" width="100%" alt="Pendora Sway Dynamic Tiling Penetration Testing Desktop Environment" />
</p>

<p align="center">
  <b>Fedora GNOME Penetration Testing Desktop Environment (Basic Install)</b><br/>
  <img src="assets/Pendora-Gnome.png" width="100%" alt="Pendora GNOME Penetration Testing Desktop Environment" />
</p>

---

## Fedora Server vs GNOME Desktop — Which Path?

Pendora has **two distinct install paths** — pick the one matching your host:

| Your Host | Path | What Happens |
|---|---|---|
| **Fedora Workstation / GNOME desktop** | One pass: `--basic`, `--sway`, or `--all` | The desktop and login manager already exist; Pendora layers the pentest tooling on top (and optionally swaps in Sway). |
| **Fedora Server minimal** | **Two passes: `--server` → reboot → `--all`** | The server ships **no desktop, no display manager, and a bare `/home/USER`** (no Downloads/Documents/Pictures). Phase 1 provisions the full Sway desktop stack, the greetd login manager, XDG user folders and server hardening; phase 2 adds the pentest toolkit. |

### Server Prerequisites (before cloning)

Fedora Server minimal ships **without `git`** and with a stock package base. **Update the system and install git before cloning the repository** — the clone itself depends on it:

```bash
# On a fresh Fedora Server minimal host, BEFORE cloning:
sudo dnf upgrade -y
sudo dnf install -y git

# Now clone and enter the repository
git clone https://github.com/sec-moose/pendora.git
cd pendora
```

### Server Quick Flow

```bash
# Phase 1: Sway desktop, greetd + Noctalia greeter, XDG user folders,
#          cockpit.socket disabled, Plymouth spinner (reboot prompt on completion)
./install.sh --server

# ... reboot, log in at the Noctalia greeter ...

# Phase 2: full pentest toolkit
./install.sh --all
```

Full details, the phase-1 verification checklist and all guardrails: **[Usage Instructions → 7. Server Minimal / Two-Phase Install](#7-server-minimal--two-phase-install---server---s--dry-run-verified)** below.

---

## Requirements & Test Environment

The scripts and package templates in this project are designed, tested, and validated against the following target environment:

* **Operating System**: Up-to-date [Fedora Workstation](https://fedoraproject.org/workstation/) (GNOME Desktop)
* **Virtualization**: Virtual Machine deployed in **Virtual Machine Manager (`virt-manager`)** powered by **QEMU + KVM**
* **Minimum Tested Baseline**: **4 Virtual Cores (vCPUs)**, **4 GB RAM**, and **25 GB Virtual Hard Drive (Disk)**
* **Server Test System**: **8 vCPUs**, **8 GB RAM**, **80 GB Disk** — **BTRFS (encrypted)** *(Fedora Server minimal host validating the `--server` install path)*
* **Recommended Specs for Active Use**:
  * **Processor**: **8 Virtual Cores (vCPUs)** *(recommended for fast multithreaded scanning and cracking: nmap, masscan, ffuf)*
  * **Memory**: **Minimum 8 GB RAM** *(recommended for running concurrent container stacks: SysReptor, BloodHound, and Portainer alongside Burp Suite and browser)*
  * **Total Disk Space**: **35–50 GB** *(provides comfortable headroom beyond the ~11 GB install footprint for wordlists, database dumps, and captures)*
* **Storage Footprint Details**:
  * **Installation Size**: The full script deploys **~11 GB** of software across native RPMs, Pipx virtualenvs, standalone tools, wordlists (SecLists), and Docker container images. During active installation, peak usage reaches **~18–19 GB** due to temporary package caches and container layer downloads.
  * **Minimum VM Disk**: **25 GB** *(tested working baseline for a clean installation)*.
* **Privileges**: Regular user account with `sudo` permissions (**do NOT run the script as `sudo`**)
* **Connectivity**: Active internet connection to reach Fedora DNF mirrors, GitHub, PyPI, and Docker Hub
### Prerequisites Before Running

1. **Update System First**:
   Always perform a full system update before executing the script:
   ```bash
   sudo dnf upgrade --refresh -y
   ```
   *(Reboot the VM if a new kernel or systemd packages were installed).*

2. **Execution Permissions & Non-Root Execution**:
   > ⚠️ **Important:** **Do NOT run `install.sh` as `sudo`** (i.e. avoid `sudo ./install.sh`).
   > Always run it as your regular user: `./install.sh --all`.
   > The script handles `sudo` internally for tasks requiring root (DNF, hostname, Docker service). Running the entire script under `sudo` will incorrectly install user tools (`pipx`, `.zshrc`) into `/root/` instead of your user environment.

3. **Installation Duration, Prompts & Network Downloads**:
   * **Attendance Required**: The full installation takes significant time to complete (typically 15–30 minutes depending on your hardware and network connection) as it installs 150 RPMs, builds Python wheels, downloads multi-gigabyte wordlists (SecLists), and pulls Docker container images.
   * **Sudo & Interactive Pauses**: Keep an eye on the terminal. The script periodically requests your `sudo` password for privileged operations and pauses to present generated credential cards (Portainer setup token, SysReptor credentials, BloodHound password) waiting for `[Enter]` to proceed.
   * **OWASP ZAP & Dev Tunnels Downloads**: During the upstream installations, downloading **OWASP ZAP** (Flatpak runtimes: `org.freedesktop.Platform`, GNOME runtime, codecs) and the standalone **Microsoft Dev Tunnels CLI** (`devtunnel`) binary takes time. The terminal may appear frozen or idle for several minutes while downloading these packages. **This is completely normal and has not hung during testing** — do not terminate the process; it will proceed automatically once the downloads finish.
---

## Directory Structure

```text
pendora/
├── install.sh                  # Central orchestrator and deployment script
├── README.md                   # Project documentation
├── TODO.md                     # Project roadmap, planned tools & upgrades
├── pkg-lists/                  # Plain-text native DNF package lists
│   ├── 00-base.list            # System environment, compilers, stow, zsh, tmux, pipx
│   ├── 10-networking.list      # Port scanners, DNS enumeration, sniffers, VPN, routing
│   ├── 20-web.list             # Web security discovery & fuzzers (ffuf, gobuster, etc.)
│   ├── 30-forensics.list       # Reverse engineering, debuggers, static analysis (radare2, gdb)
│   ├── 40-auditing.list        # Password cracking & credential auditing (john, hashcat, hydra)
│   ├── 50-wireless.list        # 802.11 wireless security (aircrack-ng, kismet, reaver)
│   ├── 60-docker.list          # Docker daemon (moby-engine), CLI, and Docker Compose
│   └── 70-sway.list            # Sway tiling compositor, portals, Noctalia shell, dependencies
├── pipx-lists/                 # Isolated Python tool lists
│   └── pipx-tools.list         # netexec (git), impacket, certipy-ad, bloodhound-ce, updog, etc.
├── community-lists/            # OPT-IN community tier (only with --community)
│   └── forensics-community.list # zsteg (rubygem), Ghidra 12.2 (zip + pinned sha256)
├── upstreams/                  # Standalone third-party installers
│   ├── install-upstreams.sh    # Metasploit, Burp, SecLists, Evil-WinRM, ZAP, Font, RustScan, Naabu, Kerbrute, Portainer, SysReptor, BloodHound, Dev Tunnels, Responder
│   └── README.md
├── alacritty/                  # Alacritty terminal & Catppuccin Macchiato theme
│   └── .config/alacritty/      # alacritty.toml, catppuccin-macchiato.toml (Stow-compatible)
├── btop/                       # btop resource monitor & Catppuccin Macchiato theme
│   └── .config/btop/           # btop.conf, themes/pendora.theme (Stow-compatible)
├── fastfetch/                  # fastfetch system info & Pendora shield ASCII logo
│   └── .config/fastfetch/      # config.jsonc — Catppuccin Macchiato, Kali-style prompt (Stow-compatible)
├── sway/                       # Sway tiling window manager & Noctalia shell
│   └── .config/sway/           # config (Stow-compatible)
│   └── .config/noctalia/       # config.toml, palettes/Pendora.json (Stow-compatible)
├── nvim/                       # Neovim, LazyVim & Catppuccin Macchiato theme
│   └── .config/nvim/           # init.lua, lazy.lua, plugins/colorscheme.lua (Stow-compatible)
└── zsh/                        # Shell styling & dotfiles
    └── .zshrc                  # Kali prompt with Fedora logo and pentesting shortcuts
```

---

## Web Services & Dashboards

| Service | Port / URL | Credentials | Auto-start after reboot |
|---|---|---|---|
| **Portainer CE** | `https://localhost:9443` | User `admin`; Setup Token saved to `/opt/portainer/admin_setup.txt` — complete web setup within **5 minutes** of first launch | ✅ Yes (`restart: always`) |
| **SysReptor** | `http://localhost:8000` | User `reptor`; password in `/opt/sysreptor/admin_credentials.txt` | ❌ No |
| **BloodHound CE** | `http://localhost:8080` | User `admin`; password in `/opt/bloodhound/admin_credentials.txt` | ❌ No |

> ℹ️ **SELinux note (Portainer)**: on enforcing hosts the deployed compose uses `security_opt: [label:disable]`; container-selinux otherwise denies Portainer's docker.sock connection (RHBZ #1758227).
> ▶️ **After a reboot**, start SysReptor with `cd /opt/sysreptor/sysreptor/deploy && sudo docker compose up -d` and BloodHound with `cd /opt/bloodhound && sudo docker compose up -d` (or via Portainer). BloodHound needs ~8 GB RAM (exit 137 = OOM).
> 🔑 **SysReptor password reset**: `cd /opt/sysreptor/sysreptor/deploy && sudo docker compose exec app python3 manage.py changepassword reptor`

> ⚠️ **Security note**: the credential files above (`/opt/portainer/admin_setup.txt`, `/opt/sysreptor/admin_credentials.txt`, `/opt/bloodhound/admin_credentials.txt`) are **plaintext bootstrap records**. Copy the credentials into a password manager on first login, then delete the files: `sudo rm -f /opt/portainer/admin_setup.txt /opt/sysreptor/admin_credentials.txt /opt/bloodhound/admin_credentials.txt`

*(For full credentials, startup commands, and terminal workflows across all categories, see the [Tool Reference Guide](assets/TOOL_REFERENCE.md)).*
> ℹ️ **Third-Party Script Notice**: The SysReptor deployment pulls and executes the vendor's official installer from [`https://docs.sysreptor.com/install.sh`](https://docs.sysreptor.com/install.sh). Users should always review third-party scripts before running them.



## How to Customize Package Lists

All files in `pkg-lists/` and `pipx-lists/` are structured for manual editing. The parser in `install.sh` automatically ignores empty lines and strips inline comments (`# ...`).

* **To disable a tool temporarily**: Prepend a `#` to the line:
  ```text
  # masscan                     # Ultra-fast TCP port scanner
  ```
* **To remove a tool permanently from the list**: Delete the line from the file. (This will not uninstall the tool if it is already installed.)
* **To add a new package**: Add the package name on a new line (inline comments optional):
  ```text
  cifs-utils                    # SMB/CIFS filesystem mount utilities
  ```
* **Community lists** (`community-lists/`, opt-in via `--community`) use typed lines instead of bare package names:
  ```text
  gem:<name>                        # RubyGem, installed system-wide (gem install)
  pipx:<spec>                       # PyPI package in an isolated env (spec may carry [extras])
  binary:<name>|<url>|<sha256>      # release binary: download, verify sha256, install
  jar:<name>|<url>|<sha256>         # jar in /usr/local/lib + java -jar wrapper in /usr/local/bin
  zip:<name>|<url>|<sha256>         # release archive extracted under /opt + launcher symlinks
  ```

  `binary:`/`jar:`/`zip:` lines **must** carry a sha256 — an unfilled entry is a hard error at install time; nothing unverified is ever installed.

---

## Usage Instructions

Make sure the installer scripts are executable:

```bash
chmod +x install.sh upstreams/install-upstreams.sh
```

*(Run all commands as your regular user, never with `sudo ./install.sh`)*

### 1. Inspect Available Modules & Tool Counts
View a complete summary of all available package categories, Pipx tools, and upstream services:

```bash
./install.sh --list
```

### 2. Dry-Run Simulation (Recommended First Step)
Simulate execution to view every planned command and package without making system changes:

```bash
# Preview full installation across all four tiers
./install.sh --all --dry-run

# Preview only native DNF package installations
./install.sh --dry-run
```

### 3. Modular / Granular Installation
Install only the specific components you need:

```bash
# Install specific DNF categories only
./install.sh -c 10-networking -c 30-forensics

# Install only Docker engine packages
./install.sh -c 60-docker

# Install Docker engine AND deploy all containers (Portainer, SysReptor, BloodHound)
./install.sh --docker
# Install only Pipx-isolated Python security tools
./install.sh --pipx

# Deploy only the Kali/Fedora Zsh configuration
./install.sh --zsh

# Deploy complete Sway desktop stack, Noctalia shell, Zsh, Neovim, Alacritty & wallpapers
./install.sh --sway

# Deploy Alacritty terminal configuration & Catppuccin theme
./install.sh --alacritty

# Deploy Neovim/LazyVim configuration & Catppuccin theme
./install.sh --nvim
# Deploy and apply Pendora custom desktop wallpapers
./install.sh --wallpaper

# Set system hostname to 'pendora'
./install.sh --hostname
# Run all standalone upstream installers directly (Metasploit, Burp, SecLists, etc.)
# Note: this also deploys the Docker container stacks (Portainer, SysReptor, BloodHound)
./install.sh --upstreams

# Install packages from a custom package list file
./install.sh --file my-packages.list

# Run specific upstream targets directly
./upstreams/install-upstreams.sh portainer sysreptor bloodhound devtunnel responder hack-font
```

### 4. Sway Dynamic Desktop (`--sway` / `-W`) — Tested & Verified
Deploys the complete standalone Sway Wayland tiling compositor, Noctalia shell, dynamic opacity, Hack Nerd Font, and terminal configurations:

```bash
# Interactive run
./install.sh --sway

# Non-interactive automated run
./install.sh --sway --yes
```

### 5. Basic Installation (`--basic` / `-b`) — Tested & Verified
Installs the complete penetration testing environment (all security packages 00-60, Pipx tools, upstreams, Docker containers, Zsh, Alacritty, Neovim, hostname) while keeping your existing GNOME desktop intact:

```bash
# Interactive run
./install.sh --basic

# Non-interactive automated run
./install.sh --basic --yes
```

### 6. Full Installation (`--all` / `-a`) — Tested & Verified
Installs the complete penetration testing toolkit (all native security packages 00–70, Pipx tools, Upstream suites, Docker containers) and configures the standalone Sway dynamic tiling desktop with the Noctalia shell, screensharing portal services, and dotfiles in a single automated pass:

```bash
# Interactive run
./install.sh --all

# Non-interactive automated run (automatically reboots host in 5s upon completion)
./install.sh --all --yes

# Headless automated run without automatic reboot
./install.sh --all --yes --no-reboot
```

### 7. Server Minimal / Two-Phase Install (`--server` / `-S`) — Dry-Run Verified
Phase 1 provisions a bootable Sway desktop on a Fedora Server **minimal** base (no GNOME or GDM required). It installs the Sway stack (`00-base.list` + `70-sway.list`), creates the standard XDG user directories (`xdg-user-dirs-update` — Server minimal ships a bare `/home/USER`), configures the **greetd** display manager with the **Noctalia greeter** (built from the pinned upstream tag `v1.7.0`; falls back to `tuigreet` if the build fails), applies VM guest fixes (`WLR_NO_HARDWARE_CURSORS=1`, `spice-vdagentd`), disables the Cockpit web console socket on Fedora Server (`cockpit.socket`), and sets the Plymouth boot splash to the `spinner` theme. Pentest tools are deliberately excluded from phase 1:

```bash
# Phase 1 (reboots on completion)
./install.sh --server

# Phase 1 without the automatic reboot
./install.sh --server --no-reboot
```

After the reboot, log in at the Noctalia greeter and run phase 2 for the full pentest toolkit:

```bash
./install.sh --all
```

Phase 1 guardrails: `--server` and `--basic` are mutually exclusive; the run refuses to proceed if another display manager (gdm/sddm/lightdm/lxdm/xdm) is enabled or active; and the noctalia-greeter build is verified against a pinned upstream commit (`af0bf4b…`, tag `v1.7.0`) — a mismatch aborts the build and falls back to `tuigreet`.

Phase 1 verification checklist: greeter appears after reboot → login lands in the Sway session → `/run/spice-vdagentd/spice-vdagent-sock` exists → host↔guest copy-paste works (`wl-copy`/`wl-paste` round-trip) → `$mod+b` opens Firefox.

> ⚠️ **noctalia-greeter is not yet packaged in the official Fedora repositories** — `--server` builds it from the pinned upstream tag (all build dependencies come from official Fedora repos). Track the packaging watch item in [TODO.md](TODO.md); `greetd` + `tuigreet` from official repositories remain the always-working fallback path.

### 8. Community Opt-in Tier (`--community`) — New

Installs every line of every `community-lists/*.list` — tools that are **not packaged in Fedora** and are deliberately kept out of the base profiles:

```bash
./install.sh --community            # standalone; combinable with --dry-run / --yes
./install.sh --community --dry-run  # preview the plan
```

Currently: `gem:zsteg` (LSB stego sweep) and `zip:ghidra` 12.2 (release asset downloaded over HTTPS and verified against the pinned sha256 before extraction; symlinked `ghidra` / `analyzeHeadless` into `/usr/local/bin`). Ghidra needs `java-25-openjdk-devel` from `pkg-lists/30-forensics.list` — run a DNF profile first, or install the JDK manually. `binary:`/`jar:`/`zip:` manifest lines must carry a sha256; an unfilled or `pin-at-exec` entry is a hard error — Pendora never installs unverified payloads.

`--community` is **never** triggered by `--basic`, `--sway`, `--server`, or `--all`; it is standalone by design (`community-lists/` sits outside the `pkg-lists/` glob).

## Post-Installation

All shell configurations, font definitions, and group memberships are **automated** during execution:

* **Default Login Shell**: Automatically updated to Zsh (`/bin/zsh`) for your user account.
* **Docker Permissions**: Your user is added to the `docker` supplementary group.
* **Terminal Iconography**: Alacritty is pre-configured with `Hack Nerd Font` to render the Fedora prompt logos and glyphs.

To apply new group memberships and graphical session targets, reboot the system (automated when `--yes` is used, unless `--no-reboot` is passed):

```bash
sudo reboot
```

---

## Known Issues & Work in Progress

* **SysReptor & BloodHound CE do not auto-start after reboot (by design)**:  
  Both container stacks intentionally have no restart policy — start them after a reboot via Portainer, or manually:  
  `cd /opt/sysreptor/sysreptor/deploy && sudo docker compose up -d` · `cd /opt/bloodhound && sudo docker compose up -d`  
  > ℹ️ **Isolated Scope**: Portainer CE auto-starts on boot (`restart: always`) and manages all three stacks.

* **Sway Virtual Machine Viewer Rescaling (Partially Resolved)**:  
  When running the Sway session inside a virtual machine (e.g., `virt-manager` / QEMU with SPICE):
  * **Window Rescaling**: The session boots at a fixed `3440x1440` output pin (ultrawide VM standard). The virtio-gpu EDID advertises no ultrawide modes, so the boot mode must come from the hypervisor: add a `<resolution x='3440' y='1440'/>` subelement to the virtio `<model>` in the domain XML (libvirt ≥ 5.9.0). Live resize still does not propagate — the guest reads the mode only at display-pipeline start — unless the model also carries `blob='on'` (libvirt ≥ 9.2.0, QEMU ≥ 6.1), which enables true dynamic scanout.
  * **Host-to-VM Clipboard Sharing (Resolved & Verified)**: Bidirectional copy-paste between host and guest operates out of the box via the integrated `sway-spice-clipboard-bridge` service and `spice-vdagent -x`.  

> 📌 **Project Roadmap**: For upcoming feature additions, tool expansions, and installer improvements, check [TODO.md](TODO.md).
