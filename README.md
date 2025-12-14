# Famiglia Desktop

The official desktop application for **Famiglia** - a federated group communication platform.

## What is Famiglia?

Famiglia combines the best of Slack, Discord, and Mastodon into a single platform that's open, federated, and built for community collaboration:

- **Real-time Chat** - Group chat rooms with markdown, mentions, file attachments, and threading
- **Video Huddles** - Instant video calls with screen sharing
- **Group Blogging** - Publish posts that federate across the fediverse via ActivityPub
- **Custom Apps** - Build structured data apps (kanban boards, calendars, databases) within your groups
- **AI Assistants** - Per-group AI assistants with access to your group's context and files
- **Federation** - Connect with other Famiglia instances and the broader fediverse (Mastodon, etc.)

Each group can run on its own server, giving communities full control over their data and moderation.

---

## Download

| Platform | Download | Requirements |
|----------|----------|--------------|
| **macOS** | [Famiglia.dmg](../../releases/latest/download/Famiglia-universal.dmg) | macOS 10.15+ (Intel & Apple Silicon) |
| **Windows** | [Famiglia-Setup.exe](../../releases/latest/download/Famiglia-Setup.exe) | Windows 10+ |
| **Linux** | [Famiglia.AppImage](../../releases/latest/download/Famiglia.AppImage) | Most modern distros |
| **Linux (deb)** | [famiglia.deb](../../releases/latest/download/famiglia-desktop_amd64.deb) | Debian/Ubuntu |

Or browse [all releases](../../releases) for older versions.

---

## Features

- **Multi-Account Support** - Connect to multiple Famiglia servers and switch between them instantly
- **Native Experience** - Slack-like frameless window with custom titlebar and system tray integration
- **Secure Storage** - Credentials stored in your OS keychain (macOS Keychain, Windows Credential Manager, Linux Secret Service)
- **Auto-Updates** - Automatically checks for and installs updates
- **Desktop Notifications** - Native OS notifications with badge counts
- **Global Search** - Quick search across all your groups with `Cmd+K` / `Ctrl+K`
- **Deep Links** - Open `famiglia://` links directly in the app

---

## Installation

### macOS

1. Download [Famiglia.dmg](../../releases/latest/download/Famiglia-universal.dmg)
2. Open the DMG file
3. Drag **Famiglia** to your **Applications** folder
4. On first launch, right-click the app and select **Open** (required for apps downloaded outside the App Store)

**Note:** The app is signed and notarized by Apple, so you shouldn't see "app is damaged" warnings. If you do, run:
```bash
xattr -cr /Applications/Famiglia.app
```

### Windows

1. Download [Famiglia-Setup.exe](../../releases/latest/download/Famiglia-Setup.exe)
2. Run the installer
3. Follow the installation prompts
4. Launch Famiglia from the Start menu or desktop shortcut

**Note:** Windows may show a SmartScreen warning on first launch. Click "More info" → "Run anyway".

### Linux

#### AppImage (Recommended)
```bash
# Download
wget https://github.com/xfeldman/famiglia-desktop/releases/latest/download/Famiglia.AppImage

# Make executable
chmod +x Famiglia.AppImage

# Run
./Famiglia.AppImage
```

#### Debian/Ubuntu
```bash
# Download and install
wget https://github.com/xfeldman/famiglia-desktop/releases/latest/download/famiglia-desktop_amd64.deb
sudo dpkg -i famiglia-desktop_amd64.deb

# Launch
famiglia-desktop
```

---

## Getting Started

1. **Launch the app** - You'll see a welcome screen
2. **Add your first account** - Enter your Famiglia server URL (e.g., `famiglia.example.com`)
3. **Sign in** - Complete authentication via Google or email
4. **Start using Famiglia!** - Access your groups, chats, and content

### Adding Multiple Accounts

Click your avatar at the bottom of the sidebar → **Add Account** to connect additional Famiglia servers.

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Cmd+K` / `Ctrl+K` | Open search |
| `Cmd+[` / `Alt+Left` | Go back |
| `Cmd+]` / `Alt+Right` | Go forward |
| `Cmd+Q` / `Alt+F4` | Quit |

---

## Auto-Updates

The app automatically checks for updates:
- 5 seconds after launch
- Every 4 hours while running

When an update is available, you'll see a prompt to download and install. Updates are applied on restart.

---

## Troubleshooting

### macOS: "Famiglia is damaged and can't be opened"

This can happen with unsigned development builds. For official releases, this shouldn't occur. If it does:
```bash
xattr -cr /Applications/Famiglia.app
```

### Windows: SmartScreen warning

Windows SmartScreen may warn about the app on first launch because it's new. Click **More info** → **Run anyway**. This is safe for official releases.

### Linux: App won't launch

Ensure you have the required dependencies:
```bash
# Debian/Ubuntu
sudo apt install libgtk-3-0 libnotify4 libnss3 libxss1 libxtst6 xdg-utils libatspi2.0-0 libuuid1 libsecret-1-0
```

### Auto-updates not working

- Make sure you're running an official release (not a development build)
- Check your internet connection
- Try manually downloading the latest release from this page

### App shows blank screen

1. Check that your Famiglia server is running and accessible
2. Try signing out and back in
3. Clear app data and restart

---

## Privacy & Security

- **Local storage**: Account data and settings are stored locally on your device
- **Secure credentials**: Passwords and tokens are stored in your OS keychain, not in plaintext
- **No telemetry**: The desktop app doesn't collect any usage data
- **Your data, your server**: Each Famiglia instance is independently operated

---

## System Requirements

| Platform | Minimum Version | Architecture |
|----------|-----------------|--------------|
| macOS | 10.15 (Catalina) | Intel & Apple Silicon (Universal) |
| Windows | Windows 10 | x64 |
| Linux | glibc 2.28+ | x64 |

---

## Support

For help and support, contact your Famiglia server administrator or visit your server's help resources.

---

## License

MIT License

---

**Built with [Electron](https://www.electronjs.org/) for the Famiglia federated platform.**
