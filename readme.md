### Overview
This script is intended for fresh Windows 11 Pro installations. It removes preinstalled bloat, hardens privacy settings, disables select services/tasks, and installs a developer workstation stack using Chocolatey. It also configures a convenient context menu entry to open Windows Terminal in the current folder.

### What the script does
- Debloats Windows AppX and provisioned apps (keeps a small whitelist)
- Removes additional specified Microsoft Store apps
- Disables or stops select services and scheduled tasks (e.g., Diagnostics Tracking)
- Applies privacy and telemetry-reduction registry settings (search, feedback, content suggestions, Wi‑Fi Sense, live tiles, location, etc.)
- Optionally removes Cortana (no-op on some Windows 11 builds)
- Optionally disables Windows Store via policy
- Optionally installs WSL
- Reinstalls Windows Terminal after cleanup
- Adds “Open this folder in terminal” to the right‑click menu

### Software installed (via Chocolatey)
- Steam
- Docker Desktop
- Notepad++
- FileZilla
- JetBrains Toolbox
- Visual Studio Code
- Git
- Anki (2.1.7)
- qBittorrent
- Private Internet Access
- ONLYOFFICE
- 7-Zip
- VLC
- Slack
- Telegram
- Node.js
- Insomnia REST client
- GIMP
- PHP
- Python
- OpenJDK
- OpenSSH and OpenSSL
- Composer
- GitHub Desktop
- gsudo

### AI apps (via winget)
- Claude Desktop
- Claude CLI (Claude Code)
- ChatGPT Desktop (Microsoft Store)
- Gemini Desktop

### Requirements
- Run in PowerShell as Administrator (script enforces elevation)
- Internet access for Chocolatey and package downloads
- PowerShell script execution enabled

To relax execution policy temporarily for the current process only:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
```

If you choose to set a machine-wide policy (less recommended):

```powershell
Set-ExecutionPolicy -ExecutionPolicy Unrestricted
```

### How to run
1. Open PowerShell as Administrator
2. Optional: enable script execution as shown above
3. Execute the script:

```powershell
cd <path-to-repo>
.\winstarterscript
```

### Notes and cautions
- Disabling Windows Update (`wuauserv`) can impact security and Store/WSL functionality; review before use
- `wsl --install` may require a reboot and user interaction; consider running it separately or at the end
- App removals and Store policy changes can affect Windows features and future Store installs
- Some actions are version-dependent; certain removals may no-op on newer Windows 11 builds

### Customization
- Edit the AppX removal lists and package install list to suit your workflow
- Comment out sections you do not want (e.g., WSL install, Store policy changes)

