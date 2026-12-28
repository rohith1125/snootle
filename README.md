# Snootle

<p>
<img src="assets/corgi-0-happy.png" width="96" alt="Corgi">
<img src="assets/shiba-0-sit.png" width="96" alt="Shiba Inu">
<img src="assets/frenchie-0-sit.png" width="96" alt="French Bulldog">
<img src="assets/hedgehog-0-sit.png" width="96" alt="Hedgehog">
<img src="assets/axolotl-0-sit.png" width="96" alt="Axolotl">
<img src="assets/chinchilla-0-sit.png" width="96" alt="Chinchilla">
</p>

A tiny pixel pet that lives on your Mac. It naps while you're away, cheers you on while you type,
and tells you the moment **Claude Code** needs you — you can even approve Claude's permission
prompts right from the pet.

<p><img src="assets/demo.gif" width="640" alt="Animated drawing: Claude Code asks to run a command, the corgi jumps up, a card appears, Allow once is clicked, and the corgi celebrates when the tests pass."></p>

**[⬇ Download Snootle for Mac](https://github.com/rohith1125/snootle/releases/latest/download/Snootle.dmg)** ·
[Website](https://rohith1125.github.io/snootle/) · [All releases](https://github.com/rohith1125/snootle/releases)

macOS 14 Sonoma or later · Apple Silicon and Intel · free beta, every pet unlocked

## Install
1. Open `Snootle.dmg` and drag **Snootle** into **Applications**.
2. Open Snootle. If macOS says it can't be opened or verified, click **Done**, then go to
   **System Settings → Privacy & Security**, scroll down and click **Open Anyway** (once).
3. To connect Claude Code: open Snootle Settings (open the app again, or right-click the pet) →
   **Connect Claude Code…**. New Claude Code sessions will drive your pet.

Typing reactions need no permission. Snootle checks for updates by itself.

## What it does

**Your pet**
- Nine animals: corgi, shiba inu, French bulldog, hedgehog, axolotl, chinchilla, cat, bunny and duckling. Up to three at once, or your own picture
- Wanders, naps, reacts to typing, chases fast cursor flicks, loves being petted, and can stand on your windows
- Hatches from an egg, levels up, collects hats, gets hungry, plays ball, and has its own voice
- Knows how your Mac feels: sleepy on low battery, panting when it's hot, still in Low Power Mode

**Claude Code**
- Shows what Claude is doing, celebrates when it's done, and tells you when it needs you. Click the pet to jump to that window
- **Allow once / Deny** permission prompts from a card above the pet. Long commands can be read in full, plans can be reviewed, edits show
  what changes, and you can say why you deny. Allow always needs your click; **⌃⌥D** denies
- Answer Claude's questions from the card
- Plan limits for Claude and Codex, with warnings at 80% and 95%
- Sessions dashboard, daily recap, and a journal with achievements

**Other AI tools**

| | Follows your work | Permission cards | Tested with |
|---|---|---|---|
| opencode, Codex, Qwen Code | ✓ | ✓ | the real program and a stand-in AI model |
| Copilot CLI, Gemini CLI, Kimi Code | ✓ | | the real program and a stand-in AI model |
| Kiro (cards need CLI 3.4 or newer) | ✓ | ✓ | simulated events only |
| Cursor, Grok Build, Antigravity, Droid | ✓ | | simulated events only |

Cursor and Antigravity don't announce that they're waiting for you, so the pet can only say "maybe waiting for you".
Put `snootle-run` in front of any other command to follow that too.

**Away from your desk** (all optional and off by default)
- Allow or Deny from your phone through your own Telegram bot
- Short alerts on Slack or your phone (ntfy)
- Follow AI tools on a server over your own ssh

**Looking after you**
- Stand-up, water and stretch reminders, where your pet stretches with you
- Pomodoro timer in the menu bar, with calm pets while you focus
- **⌃⌥P** hides all pets (handy for screen sharing)

Menus and settings are also in Chinese, Japanese, Korean and Spanish.

## Privacy
No Snootle account, and no telemetry unless you say yes to being counted (below). Snootle counts key presses but never sees which keys. (The optional "Speak when you press…" has
to recognize the key you pick, and is the only thing that needs the Accessibility permission.)
Its only network listener is on your own Mac (`127.0.0.1:47823`), for the AI tools you connect.

Snootle checks GitHub for updates. Beyond that, your sessions stay on your Mac unless you turn on one of these:
- **Answering from your phone** sends the whole request through Telegram. Requests that look like they hold a password are held back,
  but that check can miss some.
- **Slack and phone alerts** send only the project name and what happened.
- **Pet comments** send short excerpts of your session to Anthropic, with your own API key.
- **Being counted:** Snootle asks once, from your second day. If you say yes, it sends a random number and its version once a day, so its maker
  knows how many people use it. The service keeps that number, the version, and the first and last day it was seen. No name, no projects,
  nothing about what you do. If you say no, nothing is sent. Switch it off later in Settings and your number is deleted.
- **Say Hi…** sends your message, whether it's a hello, an idea or a problem, your email if you add one, and Snootle's version, only when you press Send.

Both go to a small service on Cloudflare, which, like any website, sees your internet address when Snootle connects. Snootle's service doesn't store it.

## Pick the next pet
[**Vote for the animal that should come next**](https://github.com/rohith1125/snootle/issues/1), or suggest your own.

## Feedback
Found a bug or have an idea? [Open an issue](https://github.com/rohith1125/snootle/issues).

This repository hosts releases and the website; the source code is private.
