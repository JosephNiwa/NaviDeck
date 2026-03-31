🧠 NaviDeck

Portable Cyberdeck Environment (Arch Linux + Hyprland)

NaviDeck is a modular, script-driven cyberdeck environment built on Arch Linux using Hyprland. It transforms a laptop into a multi-role command interface for development, networking, media, and remote system control.

This project is part of a larger goal: building a distributed personal infrastructure, where NaviDeck acts as a portable control terminal into a network of systems, services, and future AI integrations.

---

🚀 Core Features

- 🧩 Role-Based Workspace System (10 Workspaces)
  Each workspace is designed for a specific function (networking, media, remote access, etc.)

- 🕶️ Dual-Display “Jack-In” Mode
  Seamlessly transitions workloads to XR glasses for an immersive command environment

- ⚡ Script-Driven Automation
  Launch, organize, and manage entire environments using simple keybinds

- 🌐 Networked Ecosystem Integration
  
  - Tailscale (mesh VPN)
  - Syncthing (file sync)
  - SSH / NoMachine (remote access)

- 🔐 Security-Focused Workspaces
  
  - ProtonVPN
  - Tor (Firejail sandboxing)
  - Isolated experimentation environment

- 🎮 Media & Gaming Layer
  
  - Jellyfin streaming
  - Emulation (Dolphin, PCSX2)
  - Remote play (Moonlight, Steam)

---

🧠 Architecture Overview

NaviDeck is designed around functional separation via workspaces:

💻 Local Display (eDP-1)

- WS1 → Terminal Command Center
- WS2 → Network Monitoring
- WS3 → Secure Networking (VPN / Tor)
- WS4 → File Management
- WS5 → System Monitoring

🕶️ XR Display (DP-2)

- WS6 → Remote Access (SSH / NoMachine)
- WS7 → Web / Research
- WS8 → Media (Jellyfin)
- WS9 → Gaming / Streaming
- WS10 → Virtualization / Cyber Lab

---

🎮 Controls

Keybind| Function
"SUPER + G"| Activate “Jack-In” mode (XR environment)
"SUPER + SHIFT + G"| Return to local display

---

🛠️ Tech Stack

Core System

- Arch Linux
- Hyprland
- Waybar

Interface

- Ghostty (terminal)
- Neovim
- Dolphin / Yazi

Networking

- Tailscale
- Syncthing
- ProtonVPN

Monitoring

- Wireshark
- nload
- btop
- cava

Virtualization & Security

- virt-manager
- Tor Browser (Firejail)

Media & Gaming

- Jellyfin
- mpv
- Dolphin Emulator
- PCSX2
- Moonlight
- Steam

---

⚙️ Installation (WIP)

git clone https://github.com/JosephNiwa/NaviDeck.git
cd NaviDeck
chmod +x install.sh
./install.sh

«⚠️ Setup scripts are currently in progress. Manual setup is still required.»

---

📁 Project Structure (Planned)

NaviDeck/
├── config/        # Hyprland, Waybar, app configs
├── scripts/       # Automation (jack-in, workspace launch)
├── setup/         # Package + service setup
├── assets/        # Wallpapers, UI assets
├── docs/          # Architecture + notes
└── install.sh

---

🔮 Roadmap

- [ ] Full automated install script
- [ ] Config deployment system
- [ ] Modular workspace launcher
- [ ] Logging + debugging tools
- [ ] AI assistant integration (local LLM)
- [ ] Meeseeks agent framework integration
- [ ] Custom cyberdeck hardware build

---

🧠 Philosophy

NaviDeck is built on a few core ideas:

- Systems should be modular
- Interfaces should be intentional
- Everything should be scriptable
- A computer should feel like a tool, not just a desktop

---

🌍 Long-Term Vision

NaviDeck will act as a portable interface into a global personal infrastructure, including:

- Remote servers
- AI systems
- Development environments
- Multi-location deployments

---

👤 Author

Built by "JosephNiwa" (https://github.com/JosephNiwa)

---

⚡ Status

🚧 Active development — transitioning from personal setup → fully reproducible system

---

«“Not just a setup — a system.”»
