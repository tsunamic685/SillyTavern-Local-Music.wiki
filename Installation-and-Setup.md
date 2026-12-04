# Installation & Setup

Requires **SillyTavern 1.19.0 or later**.

## Step 1: Install the UI Extension

1. Open SillyTavern and click the **Extensions** icon (stacked cubes) in the top bar.
2. Click **Install extension**.
3. Paste the repository URL and click **Install**:
   ```
   https://github.com/tsunamic685/SillyTavern-Local-Music
   ```

## Step 2: Install the Companion Server Plugin

Find the `server-plugin` folder that SillyTavern just downloaded:

- **Installed for current user**:
  `SillyTavern/data/default-user/extensions/SillyTavern-Local-Music/server-plugin`
- **Installed for all users**:
  `SillyTavern/public/scripts/extensions/third-party/SillyTavern-Local-Music/server-plugin`

Copy that folder into `SillyTavern/plugins/` and rename it to `local-music`:

```text
SillyTavern/
└── plugins/
    └── local-music/
        ├── folder-picker.mjs
        ├── index.mjs
        ├── package.json
        └── scanner.mjs
```

> **Tip (Linux / macOS):** You can symlink instead of copying so extension updates automatically update the server plugin too:
> ```bash
> ln -s /path/to/SillyTavern-Local-Music/server-plugin /path/to/SillyTavern/plugins/local-music
> ```

## Step 3: Enable Server Plugins in `config.yaml`

1. Open `config.yaml` in your main `SillyTavern/` directory.
2. Find `enableServerPlugins: false` near the bottom and change it to:
   ```yaml
   enableServerPlugins: true
   ```
3. Save the file.

## Step 4: Restart SillyTavern & Verify

1. Fully close and restart SillyTavern.
2. Check the SillyTavern terminal/console output for:
   ```text
   Initializing plugin from .../plugins/local-music/index.mjs
   ```
3. In SillyTavern, open **Extensions → Local Music**.
4. Confirm the status bar at the top shows a green dot: **Plugin connected**.

## Adding Music Folders

Under **Music Folders**, you have three ways to add directories:

1. **Native OS Folder Picker**: Click the folder icon button. On the host machine (Windows, macOS, or Linux desktop), your system's native folder picker opens and immediately adds + scans whichever folder you choose.
2. **Inline Folder Browser**: **Shift+click** the folder icon button (or click it normally when browsing SillyTavern from another device/phone/LAN or on a headless server) to navigate server folders right inside SillyTavern.
3. **Type or Paste a Path**: Enter a path such as `C:\Users\You\Music` or `~/Music` and click **+ Add** (or press Enter).

Check **Scan subfolders recursively** (on by default) to include nested mood/category folders. Expand **Track Library** to filter and preview tracks with the play button.

## Security Notes

- The server plugin only serves audio files inside folders you explicitly configure.
- Symlinks escaping a configured folder and hidden dotfiles/dotfolders are ignored.
- Stream URLs use opaque track IDs (`/api/plugins/local-music/stream/:id`) rather than raw filesystem paths.
- The native OS folder picker endpoint (`/pick-folder`) only triggers for loopback (`localhost` / `127.0.0.1` / `::1`) connections so remote devices never pop up a dialog on the host desktop.
