# FiveMLauncher

A clean, practical launcher and session utility built for **FiveM** players. Whether you jump between servers, manage both **Legacy** and **Enhanced** setups, or want better visibility over your playtime and connections, this project is designed to make daily FiveM sessions faster and less cluttered.

> **Open to Use:** Feel free to take the code, adapt it, modify it, and use it in your own setup or projects.

## Why Players Find It Useful
FiveM players deal with repetitive friction—switching editions, re-entering addresses or queue links, losing track of past servers, and managing background states. **FiveMLauncher** brings those everyday workflows into one place so you spend less time setting up and more time in-game.

## Key Highlights
- **Dual Edition Support:** Quick workflows for both **FiveM Legacy** and **FiveM Enhanced**.
- **Fast Connecting:** Supports direct addresses (`IP:PORT`), `cfx.re/join/...` links, and queue URLs.
- **Server Organization:** Favorites, pinning, custom tags, and automatic/custom server logos.
- **Session & Playtime Tracking:** Keeps track of sessions, durations, and history.
- **Background & Tray Controls:** Options for minimizing to tray, auto-closing on exit, and smoother launcher behavior.

## Included Files & Setup Instructions

This project centers around **two main files/packages**—follow the instructions for the one you are using:

### 1. Portable / Executable Build (`FiveMLauncher.exe`)
Best if you want to run the launcher directly without building from source.
1. Extract the package contents into a dedicated folder (keep `Media/` and accompanying files intact).
2. Run `FiveMLauncher.exe`.
3. Open **Path Settings** and verify your FiveM Legacy / Enhanced executable paths (and Rockstar Launcher path if applicable).
4. Add your servers or use **Quick Connect**, then launch.

### 2. Source Code / Project Build
Best if you want to inspect, customize, or extend the launcher.
1. Clone or download the repository files to your machine.
2. Place your visual assets in `Media/` (or `screenshots/`) so relative image links in documentation resolve properly.
3. Open the project in your IDE / build environment, configure paths or branding as needed, and build.
4. Run the compiled output and test your server entries and tray options.

## Media & Screenshots
- **Main Logo / Banner:** Place your logo image at `Media/FiveM-Logo.png` and reference it at the top of this README.
- **UI & Feature Shots:** Drop your attached screenshots into `Media/screenshots/` (e.g., `launcher-main.png`, `server-settings.png`, `history.png`) and embed them here.

## Usage & Modification
You can freely take the code, tweak the UI or logic, bundle it for your community, or build on top of it—just keep your own release notes clear if you distribute modified builds.
