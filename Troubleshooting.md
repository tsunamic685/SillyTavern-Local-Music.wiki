# Troubleshooting

## "Server plugin not detected" (red status dot)

Check these four items in order:
1. Open `SillyTavern/config.yaml` and confirm `enableServerPlugins: true` is set and saved.
2. Verify that `SillyTavern/plugins/local-music/index.mjs` exists (and isn't nested an extra level like `plugins/local-music/server-plugin/index.mjs`).
3. Fully restart SillyTavern (reloading the browser page alone does not load server plugins).
4. Look at SillyTavern's startup terminal log for:
   ```text
   Initializing plugin from .../plugins/local-music/index.mjs
   ```

## Clicking the Folder Icon Doesn't Open the Native Picker

- **Browsing from another device (phone / LAN)**: By design, `/pick-folder` only opens a native OS dialog for loopback (`localhost` / `127.0.0.1` / `::1`) connections so it won't pop up on the host screen. Remote clients automatically fall back to the built-in inline folder browser.
- **Behind a reverse proxy on the same host**: Hold **Shift** and click the folder icon (`Shift+click`) to open the inline folder browser directly.
- **Headless Linux / Docker server**: When no `DISPLAY` / `WAYLAND_DISPLAY` or desktop dialog tool (`zenity`, `kdialog`, `python3-gi`, `python3-tk`) is available, the extension automatically falls back to the inline folder browser.
- **"A folder picker dialog is already open on the host."**: Close or cancel the previously opened OS folder dialog window on the host desktop.

## Browser Blocked Autoplay

Modern browsers block audio from starting automatically until you interact with the page (click or press a key). If a track triggers before you've clicked in the tab, the player shows **"Browser blocked autoplay — click Play to start audio."** Clicking Play once unlocks audio for the rest of the session.

## Function / Tool Call Mode Shows a Yellow Warning

- **"Function Calling is turned off in SillyTavern's Chat Completion settings"**: Open SillyTavern's **API Connections** / **Chat Completion** settings and enable **Function Calling**, then ensure your selected provider & model support tools.
- **"Current API does not support native tool calling"**: You are connected to a Text Completion API or a provider without tool calling support. Switch to **Inline tag (same message)** or **Separate AI response** mode.

## AI Picked a Track That "Cannot Be Found"

- Click **Rescan** under **Extensions → Local Music** if you recently added or renamed files.
- Expand **Track Library** to confirm the file extension is one of the supported formats (`.mp3`, `.flac`, `.m4a`, `.aac`, `.opus`, `.ogg`, `.oga`, `.wav`, `.webm`, `.weba`) and that the file is not a hidden dotfile or symlink pointing outside the configured folder.
- If your library is very large, check **Max tracks in prompt** — tracks omitted past the cap won't be visible to the AI unless you switch **Track names sent to AI** to **Folders only (saves tokens)**.

## Updating the Extension Later

- If you installed the UI extension via SillyTavern's **Manage extensions** and **copied** `server-plugin/` into `SillyTavern/plugins/local-music/`, remember to re-copy `server-plugin/` after updating the extension if any server plugin files changed (and restart SillyTavern).
- If you symlinked `server-plugin/` on Linux/macOS, updates apply automatically on the next SillyTavern restart.
