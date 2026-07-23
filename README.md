<div align="center">
  <img src="assets/NexMusic-new.png" alt="NexMusic Logo" width="140"/>

  <h1>NexMusic</h1>

  <p><strong>A robust, open-source music streaming client for Desktop</strong></p>
  <p>Ad-free experience, offline capabilities, and advanced music discovery.</p>
  <p><em>Built by NexApp</em></p>

  <br/>

  <a href="https://github.com/YOUR_GITHUB_USERNAME/NexMusic/releases/latest" style="text-decoration: none;"><img src="assets/windows-button.png" alt="Download for Windows" width="170"/></a>&nbsp;
  <a href="https://github.com/YOUR_GITHUB_USERNAME/NexMusic/releases/latest" style="text-decoration: none;"><img src="assets/mac-button.png" alt="Download for Mac" width="170"/></a>&nbsp;
  <a href="https://github.com/YOUR_GITHUB_USERNAME/NexMusic#linux" style="text-decoration: none;"><img src="assets/linux-button.png" alt="Download for Linux" width="170"/></a>
</div>

---

## Overview

NexMusic brings the premium listening experience to your computer. Built with Flutter, it streams from YouTube Music without advertisements and adds powerful desktop-centric features across Windows, macOS, and Linux.

---

## Screenshots

<div align="center">
  <img src="Screenshots/Desktop-1.png" alt="Desktop Home" width="400"/>
  <img src="Screenshots/Desktop-2.png" alt="Desktop Player" width="400"/>
  <img src="Screenshots/Desktop-3.png" alt="Desktop Library" width="400"/>
  <img src="Screenshots/Desktop-4.png" alt="Desktop Settings" width="400"/>
</div>

> Screenshots above are from the pre-rebrand build — swap in fresh NexMusic screenshots once you have them.

---

## Features

- **Ad-Free Streaming** — Uninterrupted music playback.
- **High Quality Audio** — Stream in the best available quality.
- **Offline Mode** — Download tracks and playlists for offline listening.
- **Synchronized Lyrics** — Real-time synced lyrics with AI-powered multilingual translation.
- **Cross-Platform** — Supports Windows, macOS, and Linux.
- **Smart Recommendations** — Personalized suggestions based on your listening history.
- **Sleep Timer** — Set automatic playback stop after a chosen duration.

---

## Installation

**Note** (All Platforms): Light Mode currently has layout rendering bugs. It is highly recommended to switch to Dark Mode until this is fixed.

### Windows
1. Download the latest `.exe` installer from the [Releases Page](https://github.com/YOUR_GITHUB_USERNAME/NexMusic/releases/latest).
2. Run the installer and follow the on-screen prompts.

### macOS
1. Download the `.dmg` file from the [Releases Page](https://github.com/YOUR_GITHUB_USERNAME/NexMusic/releases/latest).
2. Open the disk image and drag NexMusic to your Applications folder.
3. If you see a security warning, go to **System Settings → Privacy & Security** and allow the app.

### Linux
NexMusic is available as an AppImage, DEB, and RPM package.

1. Download the appropriate package from the [Releases Page](https://github.com/YOUR_GITHUB_USERNAME/NexMusic/releases/latest).
2. Run or install the downloaded file:
   - **AppImage** — Make it executable and run it:
     ```bash
     chmod +x NexMusic*.AppImage && ./NexMusic*.AppImage
     ```
   - **DEB/RPM** — Install via your package manager:
     ```bash
     sudo dpkg -i package.deb
     # or
     sudo rpm -i package.rpm
     ```

---

## Build from Source

Ensure Flutter is installed and configured for desktop development.

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_GITHUB_USERNAME/NexMusic.git
   cd NexMusic
   ```

2. **Enable desktop support**
   ```bash
   flutter config --enable-windows-desktop
   flutter config --enable-macos-desktop
   flutter config --enable-linux-desktop
   ```

3. **Install dependencies**
   ```bash
   flutter pub get
   ```

4. **Run the app**
   ```bash
   flutter run -d [windows|macos|linux]
   ```

5. **Build for release**
   ```bash
   flutter build [windows|macos|linux]
   ```

6. **Regenerate app icons** (after replacing `icons/NexMusic_black_bg.png` with your own artwork)
   ```bash
   flutter pub run flutter_launcher_icons
   ```

---

## Credits & Attribution

NexMusic is a rebranded fork of **[Echo Music Desktop](https://github.com/EchoMusicApp/Echo-Music-Desktop)**, which itself draws architecture and UI inspiration from **[Gyawun Music](https://github.com/sheikhhaziq/gyawun_music)**. Both are licensed under GPL-3.0. Full credit to the original authors and contributors for the groundwork this project builds on.

---

## License

This project is licensed under the GNU General Public License v3.0 — see [LICENSE](LICENSE) for details. As a derivative of GPL-3.0 licensed software, NexMusic remains open-source under the same terms.
