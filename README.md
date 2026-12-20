# MVP SENSI

A red/black Termux interface for Android device diagnostics and safe, local cleanup.

## Features
- Esports-inspired MVP SENSI terminal UI.
- Rapid animation with 1,200 distinct diagnostic/check labels.
- Device, storage and optional battery information.
- Safe cleanup limited to this tool's own temporary folder.
- No root required; no persistent background service.

## Important limitations
The 1,200 animated labels are a visual diagnostic checklist, not 1,200 real system tweaks. Android does not allow an ordinary Termux script to universally boost FPS, change GPU clocks, clear other apps' private caches, or guarantee smoother gameplay. This project does not edit game files, bypass anti-cheat, disable thermal protections, or modify system settings.

## Install in Termux
Use Termux from a trusted source. Then run:

```bash
pkg update -y
pkg install git -y
git clone https://github.com/YOUR-USERNAME/mvp-sensi.git
cd mvp-sensi
chmod +x mvp-sensi.sh
./mvp-sensi.sh
```

Optional battery details:
1. Install the matching Termux:API app from the same trusted source as Termux.
2. In Termux run `pkg install termux-api`.
3. Reopen Termux and choose Device Status.

## Upload to GitHub
1. Sign in at https://github.com and create a public repository named `mvp-sensi`.
2. Keep the README option unchecked if uploading this existing project folder.
3. On a computer, extract the ZIP and upload the project files using **Add file → Upload files → Commit changes**.
4. Or use Git in Termux:

```bash
pkg install git -y
cd /path/to/MVP-SENSI
git init
git add .
git commit -m "Initial MVP SENSI release"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/mvp-sensi.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. Never put passwords or access tokens inside the script or repository.
