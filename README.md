# NaviDeck
Cyberdeck laptop

🧠 NaviDeck

Modular Cyberdeck Environment (Arch Linux + Hyprland)

NaviDeck is a portable, script-driven cyberdeck environment built on Arch Linux and Hyprland. It transforms a standard laptop into a multi-display command center for development, networking, media, and remote system control.

This project is part of a larger vision: a distributed, AI-powered ecosystem where this device acts as a mobile interface (“deck”) into a network of machines, services, and environments.

---

🚀 Features

- 🧩 10-Workspace Architecture
  Role-based workspaces for terminal control, networking, media, gaming, and virtualization.

- 🕶️ Dual Display “Jack-In” Mode
  Seamless transition between laptop display and XR glasses environment.

- ⚡ Scripted Automation
  One-key environment switching ("Super + G") with automatic app launching and workspace setup.

- 🌐 Networked Ecosystem
  
  - Tailscale mesh networking
  - Syncthing file synchronization
  - Remote system access (SSH / NoMachine)

- 🔐 Security & Privacy Layer
  
  - ProtonVPN integration
  - Tor (sandboxed with Firejail)
  - Isolated workspace for experimentation

- 🎮 Media + Gaming Integration
  
  - Jellyfin streaming
  - Emulation (Dolphin, PCSX2)
  - Remote play (Moonlight, Steam)

- 🎨 Cyberpunk UI/UX
  
  - Hyprland animations (neon/glitch style)
  - Waybar with Japanese emoticon workspace indicators
  - Themed wallpapers and visual identity per workspace

---

🧠 System Architecture

NaviDeck is structured around functional workspace segmentation:

💻 Laptop Display (eDP-1)

Workspace| Role
WS1| Terminal Command Center
WS2| Network Monitoring
WS3| VPN / Tor / Secure Networking
WS4| File Management
WS5| System + Audio Monitoring

🕶️ XR Glasses (DP-2)

Workspace| Role
WS6| Remote Access (SSH / NoMachine)
WS7| Web / Research
WS8| Media (Jellyfin)
WS9| Gaming / Remote Play
WS10| Virtualization / Cyber Lab

---

🎮 Controls

Keybind| Action
"SUPER + G"| Activate “Jack-In” (XR workspace environment)
"SUPER + SHIFT + G"| Return to laptop workspace

---

🛠️ Tech Stack

- OS: Arch Linux
- WM: Hyprland
- Bar: Waybar
- Terminal: Ghostty
- Editor: Neovim
- File Managers: Dolphin, Yazi

Networking

- Tailscale
- Syncthing
- ProtonVPN

Tools

- Wireshark, nload, btop, cava
- Tor Browser (Firejail sandbox)
- virt-manager (VMs)

Media & Gaming

- Jellyfin
- mpv
- Dolphin Emulator
- PCSX2
- Moonlight
- Steam

---

⚙️ Current Status

⚠️ Active Development

This project is currently being structured into a modular, reproducible setup.

Upcoming improvements:

- [ ] Full install script ("install.sh")
- [ ] Config auto-deployment
- [ ] Modular workspace launcher system
- [ ] Logging + debugging tools
- [ ] Hardware cyberdeck integration

---

🔮 Vision

NaviDeck is not just a desktop setup.

It is designed to become a portable control interface for:

- AI systems (local + remote)
- Personal servers
- Cybersecurity environments
- Game development workflows
- Global infrastructure (multi-location systems)

This laptop acts as the entry point into a much larger system.

---

📁 Planned Repository Structure

navideck/
├── config/        # Hyprland, Waybar, app configs
├── scripts/       # Automation scripts (jack-in, workspace launch)
├── setup/         # Install + service setup
├── assets/        # Wallpapers, themes
├── docs/          # Architecture + notes
└── install.sh

---

🧠 Philosophy

- Everything has a role
- Everything is scriptable
- Everything is modular
- The system should feel like an interface, not just a desktop

---

🤝 Future Integration

- AI assistant system (local LLM + agents)
- “Project Meeseeks” task-based agents
- Godot-based visual interface layer
- Custom cyberdeck hardware build

---

📌 Author

Built by "JosephNiwa" (https://github.com/JosephNiwa)

---

⚡ Final Note

This project is a work in progress, but the goal is clear:

«Build a real, functional cyberdeck — not just something that looks cool, but something that does everything.»
