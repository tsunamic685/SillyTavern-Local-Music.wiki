# AI Trigger Modes

SillyTavern Local Music supports three different ways for the AI to pick and control music. You can switch between them anytime under **Extensions → Local Music → AI Trigger & Prompt Settings → How AI plays music**.

Each mode keeps its own customizable instruction template (`{{tracks}}`, `{{folders}}`, `{{current}}`), so switching modes never overwrites a template you customized for another mode.

---

## Quick Comparison

| Aspect | Inline Tag (Same Message) | Function / Tool Call | Separate AI Response |
| --- | --- | --- | --- |
| **API / Model Compatibility** | Every API & model (Text Completion, Chat Completion, local & cloud) | Chat Completion APIs + tool-capable models with Function Calling enabled | Every API & model (uses `generateRaw`) |
| **Extra LLM Calls per Turn** | **0** (same generation) | **+1** round-trip *only* when the model decides to call the tool | **+1** background call after every AI reply |
| **Main Prompt Overhead** | Track/folder list + tag rules injected into main prompt | Track/folder list + tool schema injected into main prompt | **0** — main chat prompt stays completely untouched |
| **Chat History Cleanliness** | Hidden from display & stripped from outgoing AI context by default (kept in saved message for replay) | No tags in prose (tool call handled natively by ST) | **Completely clean** — no tags or tool calls in chat messages |
| **Music Starts Timing** | As soon as the AI reply finishes | **Before** or during the AI's reply (as soon as the tool runs) | Shortly **after** the AI reply finishes |
| **Works with Inline Chat Cards** | Yes (replayable per-message cue cards) | Side widget / panel (no raw tag in message) | Side widget / panel (no raw tag in message) |
| **Best For** | Most users, local Text Completion models, lowest latency & cost | Modern tool-capable Chat Completion models (Claude, GPT, Gemini, Qwen/Llama tool models) | Preserving pure RP prompts/prose, or models that struggle with inline tags |

---

## 1. Inline Tag (Same Message) *(Default)*

The extension injects your available folders, tracks, current playback status, and tag instructions into the main prompt (`setExtensionPrompt`). When the scene calls for music, the AI appends a tag such as:

```text
[music folder="ambient" loop="playlist" shuffle="true"]
```

When **Hide raw `[music ...]` tags from chat display** is enabled, the tag is stripped visually via SillyTavern's `MessageFormatter`. And when **Strip `[music ...]` tags from chat history sent to AI** is enabled (on by default), SillyTavern's `generate_interceptor` also strips past `[music ...]` tags from outgoing prompt context before every generation—so old tags never accumulate tokens over long chats, while the saved message still keeps its tag for replayable inline cards and swipes. (You can also achieve similar stripping/hiding with a SillyTavern Regex script if you prefer custom regex rules.)

### Advantages
- **Universal compatibility**: Works on *every* backend—Text Completion (KoboldCpp, llama.cpp, TabbyAPI, Oobabooga), Chat Completion, OpenRouter, local quantized models, and older models without function calling.
- **Zero extra API calls or latency**: Music selection happens in the exact same generation as the AI's reply—no extra round-trip cost or waiting.
- **No chat-history token bloat**: With **Strip `[music ...]` tags from chat history sent to AI** enabled (default), past music tags are stripped from outgoing context while `{{current}}` tells the AI what is currently playing.
- **Swipe-friendly & replayable**: Because the cue stays in the saved message, swiping between existing replies can automatically switch music, and **Inline in Chat** mode can render replayable player cards on historical messages.
- **Forgiving parser**: Handles minor formatting slips (XML `<music ... />`, shorthand `[music: ...]`, smart quotes, missing extensions, folder names inside `play=`).

### Disadvantages
- **Adds tokens to your main prompt**: Your track/folder list and instructions occupy context on every turn (mitigated by **Grouped by folder**—the default—or **Folders only (saves tokens)** and `maxTracksInPrompt`).
- **Can occasionally leak or distract smaller models**: Very small or heavily fine-tuned RP models may occasionally misplace the tag mid-paragraph, forget it, or repeat a tag every turn despite instructions.
- **Saved chat JSON still contains the raw tag**: Even though tags are hidden in the UI and stripped from outgoing LLM context, the saved chat file retains them (if you prefer zero tags even in saved chat files, use **Separate AI response** mode or a permanent SillyTavern Regex rule).

---

## 2. Function / Tool Call (`LocalMusicControl`)

Registers a native SillyTavern function tool (`LocalMusicControl`) via `registerFunctionTool`. The extension injects a tool-focused prompt listing your available tracks/folders and tells the model to call `LocalMusicControl` rather than writing raw tags in prose.

### Advantages
- **No tags in prose or message text**: Music commands are structured JSON tool calls (`action`, `track`, `folder`, `playlist`, `loop`, `shuffle`, `volume`), keeping roleplay text clean.
- **Immediate error feedback to the AI**: If the model asks for a track or folder name that doesn't exist, the tool returns an informative message right back to the model so it can self-correct before finishing its reply.
- **Music starts early**: Because the tool executes during generation, the track begins playing even before the model finishes writing its response.
- **Zero extra calls when music doesn't change**: If the current track still fits the scene, the model simply skips calling the tool and replies in a single pass.

### Disadvantages
- **Requires Chat Completion + Function Calling**: Does not work on Text Completion backends or models that don't support native tool calling. You must also enable **Function Calling** in SillyTavern's Chat Completion settings (the extension shows a live status notice telling you if it's disabled or unsupported).
- **Extra latency/tokens when triggered**: When the model invokes the tool, SillyTavern performs a follow-up completion pass with the tool result so the model can finish its narrative reply.
- **Still injects track/folder list + tool schema into the main prompt**: Both the JSON schema and your available music list count toward main prompt tokens on every turn.
- **Model adherence varies**: Some roleplay-focused models rarely choose to call tools mid-scene unless explicitly nudged in the system prompt.

---

## 3. Separate AI Response (Background DJ)

Keeps your main chat prompt and AI replies **100% free of music instructions and tags**. After each AI reply finishes, the extension sends a quiet background request (`generateRaw`) containing only the last *N* chat messages (default: 4), your current music status, and your music library, asking the model to reply with a single `[music ...]` tag or `NONE`.

You can also trigger this on demand anytime using the **Pick Music Now** button or the `/music-auto` slash command.

### Advantages
- **Zero main-prompt pollution**: Your character card, lorebook, author's note, and main prompt remain completely untouched—no music tokens in the main conversation context and no distraction from roleplay writing quality.
- **Completely clean chat history**: Neither tags nor tool-call artifacts ever appear in your saved chat messages.
- **Focused decision-making**: Because the background call has one job ("pick music for this scene or reply `NONE`"), even models that ignore inline tags during creative RP follow the music instructions reliably.
- **Safe concurrency & chat-switching**: If a newer message arrives or you switch chats while a background DJ call is still running, the stale result is automatically cancelled and discarded.

### Disadvantages
- **One extra LLM request after every AI reply**: Doubles the number of API calls per turn (though the prompt is compact—only the last *N* messages + library—and output is capped to ~120 tokens).
- **Slight delay after the reply**: Music starts or changes a second or two *after* the character's message finishes streaming, rather than simultaneously.
- **Uses the currently active API**: On slow single-slot local servers (e.g., KoboldCpp or llama.cpp running a huge model), the background DJ request briefly occupies the GPU right after each reply.
- **No per-message inline replay cards**: Because no tags are written into chat messages, use one of the docked/floating player placements (such as **Docked Right**) to control playback.

---

## Which Mode Should You Pick?

- **Start with `Inline tag (same message)`** if you want the fastest, cheapest, works-everywhere experience—especially paired with **Strip `[music ...]` tags from chat history sent to AI** (on by default) and **Grouped by folder** (or **Folders only** for massive libraries).
- **Choose `Function / Tool Call`** if you use a strong tool-capable Chat Completion model (such as Claude, GPT, or Gemini with Function Calling enabled) and want structured calls with automatic error feedback and zero tags in prose.
- **Choose `Separate AI response`** if you never want music instructions in your character's main prompt or chat history, or if your favorite RP model writes better prose when it doesn't have to remember inline music tags.
