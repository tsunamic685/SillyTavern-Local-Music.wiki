# Tag Syntax & Folder Playback

## Command Tag Syntax

Used by **Inline Tag** mode, **Separate AI Response** mode, and optional user-sent tags (when **Also trigger music tags sent by user** is enabled).

### Single Track
```text
[music play="fantasy/tavern_lute.mp3" loop="true"]
```

### Entire Folder *(Recommended for Mood Playlists — Saves Tokens)*
Instead of listing 10–20 filenames in its output, the AI can name a folder to queue every audio file inside it (including nested subfolders):
```text
[music folder="combat" loop="playlist" shuffle="true"]
```

Play multiple folders in sequence:
```text
[music folders="ambient | fantasy" loop="playlist" shuffle="true"]
```

### Custom Playlist
Separate filenames (or folder names) with `|`:
```text
[music playlist="ambient/rainy_night.ogg | fantasy/tavern_lute.mp3 | combat/boss_theme.flac" loop="playlist" shuffle="false"]
```

### Optional Attributes
- `loop`: `true`, `false`, `track` (repeat one), `playlist` (repeat queue), or `none` (play once).
  - If a bare folder name in `play="ambient" loop="true"` resolves to multiple tracks, the loop mode automatically upgrades to `playlist` (while explicit `loop="track"` is still respected).
- `shuffle`: `true` or `false`.
- `volume`: `0.0`–`1.0` or `0%`–`100%` (multiplies your master player volume).
- `action`: `play`, `queue` (append to current queue), `pause`, `resume`, `stop`, `next`, or `prev`.

### Playback Control Shortcuts
```text
[music action="stop"]
[music action="pause"]
[music action="resume"]
[music action="next"]
[music action="prev"]
```
Shorthand forms also work: `[music stop]`, `[music pause]`, `[music resume]`, `[music next]`, `[music prev]`.

### Forgiving Variations
The parser also accepts common LLM variations automatically:
- XML-style tags: `<music play="tavern_lute.mp3" loop="true" />`
- Colon shorthand: `[music: tavern_lute.mp3]` or `[music: ambient]`
- Case-insensitive tag names (`[MUSIC ...]`) and smart/curly quotes (`“...”`)
- Tags inside markdown fenced code blocks (```` ```...``` ````) are ignored so code examples never trigger playback.

---

## How Tracks & Folders Are Resolved

When a command specifies a bare name inside `play="..."`, `playlist="..."`, or `/music-play`:
1. **Explicit folder (`combat/`, `combat/*`) or exact library folder name (`combat`)** is checked first, so a folder named `combat/` always wins over a fuzzy track match like `fantasy/combat_victory.mp3`.
2. **Track resolution** tries, in priority order:
   1. Exact `relativePath`
   2. Exact `fileName`
   3. Case-insensitive `relativePath` / `fileName`
   4. Case-insensitive filename without extension
   5. Normalized name (underscores, hyphens, and spaces unified)
   6. Suffix path match
   7. Unambiguous substring match (4+ characters, matching exactly one track)
3. **Fuzzy folder fallback** checks folder segments, root folder names, normalized folder names, and unambiguous folder substrings.

Duplicate tracks within a single playlist/folder command are automatically deduplicated while preserving order.

---

## Organizing Your Library & Saving Prompt Tokens

Organizing audio into descriptive mood folders gives the best AI results and saves tokens:

```text
Music/
├── ambient/
│   ├── rainy_night.ogg
│   └── fireplace.mp3
├── combat/
│   ├── boss_theme.flac
│   └── skirmish.mp3
├── fantasy/
│   ├── tavern_lute.mp3
│   └── quiet_village.opus
└── tension/
    └── dungeon_drone.m4a
```

Under **AI Trigger & Prompt Settings → Track names sent to AI**, you can choose how your library is formatted in the prompt:

- **Grouped by folder (recommended)** *(default)*: Mentions each folder/album name **once** as a header with its track count, followed by bare filenames underneath—giving the AI full album/mood context and exact folder names for `[music folder="..."]` without repeating long directory prefixes on every line:
  ```text
  [ambient] (2 tracks):
  - rainy_night.ogg
  - fireplace.mp3

  [combat] (2 tracks):
  - boss_theme.flac
  - skirmish.mp3
  ```
- **Relative path (includes subfolders)**: Sends a separate **Available Folders** block plus the full relative path on every track line (useful if many folders share identical filenames like `01_Intro.mp3`).
- **Filename only**: Sends **Available Folders** plus bare filenames without grouping.
- **Folders only (saves tokens)**: Sends *only* folder names and track counts—ideal for very large music libraries with thousands of files.

You can also cap prompt size with **Max tracks in prompt (0 = all)**, which caps both the track list and the folder list cleanly.
