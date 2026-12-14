# Voice Teleprompter

A real-time teleprompter that listens to you read and follows along. It highlights the word you are on, dims the words you have already said, and scrolls the script so your place stays near the top of the screen.

It is a single `index.html` file. There is no build step, no dependencies, and no server. Open it in Google Chrome and start reading.

![Prompter following the speaker](docs/screenshots/02-prompter-tracking.png)

## Features

- **Voice tracking.** Uses the browser's Web Speech API to follow what you say, including interim results, so the highlight moves as you speak.
- **Forgiving matching.** Tolerates small recognition errors, skipped words and repeated words. Spoken numbers such as "twenty" match digits such as "20" (English only).
- **Automatic recovery.** If you jump ahead or ad-lib and then return to the script, the prompter searches the whole script for your last few words and re-syncs.
- **Tracking indicator.** A status pill shows when it is following you, searching, or has lost your place.
- **Pace mode.** Auto-scroll at 60 to 240 words per minute. Works with the mic off, and your voice still corrects the position when the mic is on.
- **Click to jump.** Click any word to move the highlight there.
- **Collapsible sidebar.** Hide the controls for a clean full-width script.
- **Mirror mode** for teleprompter glass and reflector rigs.
- **Adjustable text size** from 24 px to 140 px.
- **Eight speech languages:** English (US and UK), German, French, Spanish, Italian, Portuguese (Brazil) and Dutch.
- **Remembers your settings.** Script, language and sidebar state are saved in your browser's local storage.

## Screenshots

| Script editor | Sidebar hidden |
| --- | --- |
| ![Script editor](docs/screenshots/01-editor.png) | ![Sidebar hidden](docs/screenshots/03-sidebar-hidden.png) |

| Pace mode | Mirror mode |
| --- | --- |
| ![Pace mode](docs/screenshots/04-pace-mode.png) | ![Mirror mode](docs/screenshots/05-mirror-mode.png) |

## Requirements

- **Google Chrome, version 141 or later.** Chrome has the most complete speech recognition support. Version 141 added the audio-track support this page uses to avoid repeated microphone prompts.
- A microphone.
- An internet connection. Chrome sends microphone audio to Google's speech service for recognition.

Other browsers may not support speech recognition. Pace mode still works as a plain auto-scroll there.

## Quick start

1. Download `index.html`.
2. Open it in Chrome (double-click, or drag it into a Chrome window).
3. Paste your script into the editor and choose your language.
4. Click **Start prompter** and allow microphone access when Chrome asks.
5. Start reading.

![Chrome microphone permission prompt](docs/screenshots/06-mic-permission.png)

## Controls

The sidebar on the right holds the controls.

| Control | What it does |
| --- | --- |
| **Edit script** | Go back to the editor and stop listening |
| **Restart** | Return to the first word |
| **A− / A+** | Decrease or increase text size |
| **Mirror** | Flip the text horizontally |
| **Pace** | Turn steady auto-scroll on or off, with a words-per-minute slider |
| **Mic** | Turn listening on or off |
| **Toggle button** (top right) | Show or hide the sidebar |

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Space` | Mic on or off |
| `Esc` | Back to the editor |
| `P` | Pace mode on or off |
| `H` | Show or hide the sidebar |
| `←` / `→` | Move the highlight back or forward one word |

### Tracking indicator

| State | Meaning |
| --- | --- |
| **Listening** | The mic is on and you are not speaking |
| **Tracking** (green) | Your words are matching the script |
| **Searching** (amber) | You are speaking but nothing has matched for a few seconds |
| **Lost** (red) | No match for a while. Click the word you are on to re-sync |

## How it works

1. The browser's `SpeechRecognition` API streams the words you speak, including partial results.
2. Each new spoken word is compared with the next few words of the script. A match is scored by how many of the previous three spoken words agree with the script words before it, so repeated words like "the" don't pull you to the wrong place.
3. Words are matched after removing punctuation and ignoring case. Short words are matched strictly, and longer words may differ by one character.
4. If no match happens for about 2.5 seconds and you then say three distinctive words in a row, the prompter searches the whole script and jumps to the closest match.
5. A smooth scroll loop keeps the current word on the reading line near the top of the screen.

The page asks for the microphone once and keeps the audio stream open, so Chrome's automatic recognition restarts don't prompt again.

## Privacy

- Your script stays in your browser (local storage). It is never uploaded by this page.
- Speech recognition is performed by Chrome using Google's speech service, so your voice audio is sent to Google while the mic is on. See Chrome's and Google's privacy documentation for details.
- The page loads the Lexend font from Google Fonts. Without a connection it falls back to your system font.
- There are no analytics or trackers.

## Troubleshooting

**Chrome keeps asking for the microphone.**
Chrome doesn't remember microphone permission for pages opened from disk (addresses starting with `file://`). Update to Chrome 141 or later, allow the prompt once, and leave the tab open. Pressing the Mic button off releases the microphone, so turning it on again asks again.

**"Microphone blocked."**
Click the icon at the left of the address bar, set Microphone to Allow, and reload the page.

**The highlight lags or jumps to the wrong place.**
Speak at a steady pace, use a headset or close microphone, and pick the correct language before you start. Click the word you are on to re-sync.

**Numbers or names don't match.**
Spoken number words are converted to digits for English only, and only for 0 to 20 and the tens up to 90 (for example "twenty" matches "20", but "twenty-five" does not match "25"). Names and unusual terms depend on what Chrome recognises. Consider spelling out hard words phonetically in your script.

**Nothing happens and no tracking pill appears.**
Your browser may not support the Web Speech API. Use Google Chrome.

## Limitations

- Recognition quality depends on Chrome's speech service, your microphone and your accent.
- An internet connection is required for voice tracking.
- Spoken-number matching is English only.
- Script text is plain text. Formatting is not preserved.

## Customizing

Everything lives in `index.html`:

- **Colors and layout:** edit the CSS variables at the top of the `<style>` block (`--bg`, `--hl`, `--done`, `--bw`, and so on).
- **Reading line position:** change `16vh` in the `#marker` and `#stage` rules and the `0.16` in the scroll loop so they match.
- **Languages:** add `<option value="xx-XX">` entries to the language `<select>`.

## Project layout

```
.
├── index.html
├── README.md
└── docs
    └── screenshots
        ├── 01-editor.png
        ├── 02-prompter-tracking.png
        ├── 03-sidebar-hidden.png
        ├── 04-pace-mode.png
        ├── 05-mirror-mode.png
        └── 06-mic-permission.png
```

## License
Released under the MIT License. You are free to use, copy, modify and share this project, including for commercial use.

