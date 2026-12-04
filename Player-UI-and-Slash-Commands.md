# Player UI & Slash Commands

## Player Widget Placement

Choose where the player appears under **Extensions → Local Music → Playback & Chat Behavior → Player widget placement**:

- **Docked Right (keeps chat clear)** *(default)* — Floats neatly in the right margin beside SillyTavern's chat column.
- **Docked Left** — Floats in the left margin.
- **Bottom Right / Bottom Left** — Anchored near the bottom corners.
- **Inline in Chat Messages** — Renders a replayable player card directly below messages that contain `[music ...]` cues.
- **Docked Right + Inline in Chat** — Both the persistent right-side player and per-message inline cards.
- **Extensions Panel Only** — No floating or inline widget; control everything from the Extensions drawer.

### Dragging & Minimizing the Floating Widget
- Grab the **Local Music** header bar to drag the widget anywhere on screen (its custom coordinates are saved automatically).
- Click the **pin** icon in the header to snap it back to its docked edge.
- Click the **chevron** icon to collapse it into a compact bar showing the active track and status.

## Playback Controls

Both the floating widget and the Extensions panel console stay synced in real time and provide:
- **Play / Pause**, **Previous**, **Next**, **Stop** (with optional fade)
- **Seek bar** with live elapsed / total time (powered by HTTP `Range` streaming)
- **Loop cycle**: No loop → Loop playlist (when >1 tracks) → Loop single track (`1`)
- **Shuffle toggle** (preserves original queue order when turned back off)
- **Mute & Master Volume** slider (persisted across reloads)
- **Expandable Playlist Queue** (click any track in the queue to jump straight to it)

## Supported Audio Formats

The server plugin scans and streams:

| Extension | MIME Type | Browser Support |
| --- | --- | --- |
| `.mp3` | `audio/mpeg` | All modern browsers |
| `.flac` | `audio/flac` | Firefox, Chrome, Edge, Safari |
| `.m4a` | `audio/mp4` | Chrome, Edge, Safari, Firefox (with system codecs) |
| `.aac` | `audio/aac` | All modern browsers |
| `.opus` | `audio/ogg` | Firefox, Chrome, Edge |
| `.ogg`, `.oga` | `audio/ogg` | Firefox, Chrome, Edge |
| `.wav` | `audio/wav` | All modern browsers |
| `.webm`, `.weba` | `audio/webm` | Firefox, Chrome, Edge |

*(Formats browsers cannot natively decode—such as `.wma` or ALAC-encoded `.m4a` on Linux—are not transcoded.)*

## Prompt Template Placeholders

Under **AI Trigger & Prompt Settings**, you can customize the prompt template for whichever trigger mode is active using three placeholders:

- `{{tracks}}` — Formatted track list (grouped under `[folder] (N tracks):` headers by default, or relative paths / filenames / folders-only).
- `{{folders}}` — Formatted **Available Folders** summary with effective track counts (omitted automatically when **Grouped by folder** or **Folders only** is active so folders aren't listed twice).
- `{{current}}` — Currently playing track, playlist position, loop mode, and shuffle status (when **Include currently playing track in prompt** is enabled).

Click **Reset** to restore the built-in default template for the currently selected trigger mode, and expand **Preview prompt** to inspect the exact rendered text and character count.

## Slash Commands

| Command | Description |
| --- | --- |
| `/music-play <track or folder>` | Play a track, a folder name, or a `\|`-separated list of tracks/folders (e.g., `/music-play combat` or `/music-play tavern.mp3 \| rainy_night.ogg`). |
| `/music-pause` | Toggle pause / resume on the active track. |
| `/music-stop` | Stop playback (with fade-out). |
| `/music-rescan` | Rescan all configured music folders and refresh the AI prompt. |
| `/music-auto` | Run a one-off quiet background AI request (`Separate AI response` runner) to pick music for the current scene on demand. |
