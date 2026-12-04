# SillyTavern Local Music Wiki

**SillyTavern Local Music** lets an AI choose and play local audio tracks, playlists, and entire mood folders directly inside SillyTavern.

## How It Works

Because web browsers cannot persistently read arbitrary folders from your hard drive, the project has two small parts that work together:

1. **UI Extension** — Runs inside SillyTavern. Manages your settings, injects your track/folder list into the AI (or calls a function tool / background DJ), renders the movable music player, and plays audio with the browser's `<audio>` engine.
2. **Companion Server Plugin** (`local-music`) — Runs inside SillyTavern's Node.js server. Scans your configured folders, optionally opens your OS's native folder picker, and streams audio files directly to the browser with full HTTP Range seeking.

## Quick Links

- **[Installation & Setup](Installation-and-Setup)** — Step-by-step install for Windows, macOS, and Linux, plus adding music folders and LAN/remote tips.
- **[AI Trigger Modes](Trigger-Modes)** — Detailed comparison (advantages, disadvantages, and recommendations) of **Inline Tag**, **Function / Tool Call**, and **Separate AI Response** modes.
- **[Tag Syntax & Folder Playback](AI-Tag-Syntax-and-Folders)** — Full command syntax, whole-folder playback to save tokens, fuzzy resolution rules, and library organization tips.
- **[Player UI & Slash Commands](Player-UI-and-Slash-Commands)** — Widget placement options, dragging/collapsing, supported audio formats, prompt placeholders, and slash commands.
- **[Troubleshooting](Troubleshooting)** — Fixes for common setup, browser autoplay, remote browsing, and audio format issues.

## Requirements

- **SillyTavern 1.19.0 or later**
- `enableServerPlugins: true` in SillyTavern's `config.yaml`
- Local audio files in any browser-playable format (`.mp3`, `.flac`, `.m4a`, `.aac`, `.opus`, `.ogg`, `.oga`, `.wav`, `.webm`, `.weba`)
