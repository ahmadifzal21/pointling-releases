# Pointling for Windows

**An AI companion that lives next to your cursor.** Hold a key, ask about anything on your screen, and Pointling answers
out loud, points at the exact button you need, draws on your screen while it explains, and walks you through a task one
click at a time.

> **Free and open source** under the [MIT License](https://github.com/ahmadifzal21/pointling/blob/main/LICENSE).
> The source code is at [ahmadifzal21/pointling](https://github.com/ahmadifzal21/pointling); the code for each version is
> linked from its release. The AI models Pointling downloads keep their own licences; see [License](#license).

> **Unofficial.** Pointling is an independent Windows port of [Clicky](https://github.com/farzaa/clicky), the open-source
> macOS app created by **Farza**. It is not made by, affiliated with or endorsed by Farza, Humansongs, Inc. or
> [HeyClicky](https://www.heyclicky.com/), their official app. If you want the official product, go there.

---

## Download

1. Download **[PointlingApp-win-Setup.exe](https://github.com/ahmadifzal21/pointling-releases/releases/latest/download/PointlingApp-win-Setup.exe)**, the latest version (every [release](../../releases) says what's new).
2. Run it. It installs for your Windows account only: no admin rights needed, and nothing else to install (.NET and
   Microsoft's C++ runtime come inside).
   - Windows may show **"Windows protected your PC"**, because the installer isn't code-signed yet. Click
     **More info → Run anyway**.
3. Pointling appears in the system tray (click the **^** arrow by the clock if you don't see it), and a short tour shows
   you around and helps you choose your AI.

**Requirements:** Windows 10 (version 2004 or later) or Windows 11, 64-bit; a microphone; speakers or headphones; a few
GB of free disk space (the first start downloads about 1 GB of speech models; optional voices and models add more); and
one of the AI options below.

---

## What problem does it solve?

Software is full of things you only do once in a while: exporting a PDF, fixing a printer, finding a setting three menus
deep, learning a new app. Today that means stopping what you're doing, describing your screen to a search engine or a
chatbot in words, reading a long answer, and then hunting for the button it described.

Pointling removes that gap. It can **see** your screen, so you don't have to describe it; it **talks**, so you don't have
to stop and read; and it **points**, so you don't have to hunt. It works on top of any app you already use, and it
never needs you to switch windows.

## How it works

1. **Hold `Ctrl + Alt` and speak.** ("How do I turn on dark mode here?") Let go when you're done. You can also type a
   question, or move the mouse over something while you ask "what's this?".
2. **It looks.** Pointling takes a screenshot of your screens and notes the app in front, its window title and, in a
   browser, the page you're reading.
3. **It thinks.** Your question and screenshot go to the AI you chose (see below), which decides what to say and where on
   the screen to point.
4. **It answers out loud and points.** A natural voice, generated on your PC, speaks the answer while Pointling's own
   little cursor flies to the right button and draws rings, arrows or highlights in time with the words.
5. **It guides.** For a task with several steps, it gives you one step at a time, notices when you've done it, looks at
   the new screen, and gives you the next one until you're finished.

### What else it does

- **Dictation anywhere.** Press `Ctrl + Alt + Space`, talk, press it again: your words, cleaned of "um"s and corrected
  by a small model on your PC, are typed into whatever app is in front.
- **Meeting notes without a bot.** Pointling listens to your meeting audio on your own PC, writes a live transcript, and
  gives you notes and action items at the end. No bot joins your call, and the audio is never stored.
- **Remembers what you tell it**, in a plain text file you can read and edit.
- **Small jobs on request:** copying text, showing result cards, opening Windows Settings pages, web searches, and
  longer background tasks, always after you say yes.
- **Updates itself.** New versions download quietly in the background and install the next time Pointling starts; when
  one is ready, Pointling offers to restart now. It never restarts in the middle of a question, dictation or a meeting.

## Choosing your AI

Pointling doesn't include an AI subscription. The first-run tour helps you connect one you already have:

| Option | What you need |
|---|---|
| **Claude Code** (recommended) | A Claude plan; the tour installs the Claude Code CLI and signs you in |
| **Codex** | A ChatGPT plan; the tour helps you install the Codex CLI and sign in |
| **API key** | A key for OpenAI, Anthropic, OpenRouter, or a local OpenAI-compatible server |

You can also pick a backup AI that answers if the main one is unavailable.

## Privacy

- **On your PC only:** speech-to-text (your voice becoming text), text-to-speech (Pointling's voice), dictation
  corrections, and meeting audio.
- **Sent to the AI you chose:** your question, the screenshots, and the context line (app, window title, page text when a
  browser is in front, your memory file). That provider's own privacy terms apply.
- Pointling's cursor, drawings and panel are hidden from screenshots and screen sharing, except during the very first
  setup tour, so someone helping you over a call can follow it; the meeting notes window is always hidden. Password
  boxes are never read.
- It can't run programs or open files on its own; links and background jobs wait for your click.
- Logs (timings and status) stay on your PC for 7 days. What you said is logged only if you turn that on.

## Updating and uninstalling

- **Updates:** automatic (see above). To check the version, hover over the tray icon.
- **Uninstall:** Windows **Settings → Apps → Installed apps → Pointling → Uninstall**. Your settings and history stay in
  your user folder (`%APPDATA%\Clicky` and `%LOCALAPPDATA%\Clicky`; the folder names come from the project's origins);
  delete those folders too if you want everything gone.

## Source code

Pointling's code is at [ahmadifzal21/pointling](https://github.com/ahmadifzal21/pointling). The "Source code" files
GitHub adds to each release here are only this download page, not Pointling.

## Who made it

Pointling is made by **[ahmadifzal21](https://github.com/ahmadifzal21)** as a personal project: a Windows port and
extension of Clicky, with its own local voice, dictation, meeting notes, guided walkthroughs and setup tour.

The original idea and the macOS app are by **Farza** ([@farzaa](https://github.com/farzaa)), who open-sourced
[Clicky](https://github.com/farzaa/clicky) under the MIT license. Thank you, Farza.

Pointling also stands on open models and libraries, including [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M)
(voices), [Whisper](https://github.com/openai/whisper) and NVIDIA Nemotron (speech recognition), Qwen (dictation corrections), Silero VAD, ONNX Runtime and Velopack. The full list, with each license, ships with the app as
`CREDITS.md`.

## License

- **Pointling's code:** [MIT License](https://github.com/ahmadifzal21/pointling/blob/main/LICENSE), which carries
  Pointling's copyright notice and Farza's, for the parts derived from his Clicky. Version 1.1.0 was released under the
  PolyForm Noncommercial License 1.0.0; from 1.1.1 Pointling is MIT.
- **Models and libraries:** each keeps its own licence, listed in `CREDITS.md` (it ships with the app). Most are MIT or
  Apache-2.0. One optional one restricts use: the **Woof Juno** voice is non-commercial. Pointling never downloads it unless you
  choose it.

If you think something here infringes your rights, please [open an issue](../../issues) and the author will respond.

## Getting help

Found a bug or have an idea? [Open an issue](../../issues). Please include what you did, what you expected, and what
happened; a log file from `%LOCALAPPDATA%\Clicky\logs` helps (read it first and remove anything private).
