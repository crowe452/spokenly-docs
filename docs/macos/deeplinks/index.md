[![Spokenly logo](https://spokenly.app/_next/image?url=%2Fimages%2Flogo.png&w=48&q=75)Spokenly Docs](https://spokenly.app/docs)
[![Spokenly logo](https://spokenly.app/_next/image?url=%2Fimages%2Flogo.png&w=48&q=75)Spokenly Docs](https://spokenly.app/docs)
Search
`⌘``K`
[Introduction](https://spokenly.app/docs)
Spokenly Pro
[Upgrade to Pro](https://spokenly.app/docs/upgrade-to-pro)[Sync Subscription](https://spokenly.app/docs/sync-subscription)[Support](https://spokenly.app/docs/support)
Features
[Dictionary](https://spokenly.app/docs/custom-dictionary)[Word Replacements](https://spokenly.app/docs/word-replacements)[Local Only Mode](https://spokenly.app/docs/local-only-mode)[Whisper Prompting](https://spokenly.app/docs/whisper-prompting)[Punctuation Commands](https://spokenly.app/docs/punctuation-commands)
iOS
[Clipboard Dictation](https://spokenly.app/docs/ios/clipboard-dictation)
macOS
[Agent Mode Guide](https://spokenly.app/docs/macos/agent-mode)[Deeplinks](https://spokenly.app/docs/macos/deeplinks)
[](https://discord.gg/zmEwgXE4K4)[](https://www.reddit.com/r/spokenly/)
DeeplinksSupported Deeplinks
macOS
# Deeplinks
Trigger Spokenly for macOS from other apps or scripts via the spokenly:// URL scheme.
Copy Page
Open
Spokenly for macOS supports deeplinks to start, stop, or toggle dictation. Opening one launches Spokenly (if needed) and performs the action immediately.
## [Supported Deeplinks](https://spokenly.app/docs/macos/deeplinks#supported-deeplinks)
  * `spokenly://start`: opens the recorder and begins recording with your main AI Prompt.
  * `spokenly://start?prompt_id=<prompt-uuid>`: starts recording with a specific AI Prompt by ID. If the ID is missing or invalid, Spokenly falls back to your main AI Prompt.
  * `spokenly://stop`: stops the active recording/stream and hides the recorder. If nothing is recording, the request is ignored.
  * `spokenly://toggle`: toggles recording. If already recording, it stops; if idle, it starts with your main AI Prompt.
  * `spokenly://toggle?prompt_id=<prompt-uuid>`: toggles recording using a specific AI Prompt when starting.
  * `spokenly://switch?prompt_id=<prompt-uuid>`: switches the current activation prompt to the prompt matching the given ID (no recording action is taken).


## [Examples](https://spokenly.app/docs/macos/deeplinks#examples)
```
# Start with your main prompt
open 'spokenly://start'
# Start with a specific prompt (replace with your prompt's UUID)
open 'spokenly://start?prompt_id=01234567-89AB-CDEF-0123-456789ABCDEF'
# Stop any in‑progress recording
open 'spokenly://stop'
# Toggle: start if idle, stop if already recording
open 'spokenly://toggle'
# Toggle with a specific prompt
open 'spokenly://toggle?prompt_id=01234567-89AB-CDEF-0123-456789ABCDEF'
# Switch the active prompt (does not start recording)
open 'spokenly://switch?prompt_id=01234567-89AB-CDEF-0123-456789ABCDEF'
```

> **Tip:** You can hook these URLs into launchers or automation tools (e.g., LeaderKey) and bind them to hotkeys.
## [Find Your AI Prompt ID](https://spokenly.app/docs/macos/deeplinks#find-your-ai-prompt-id)
Open Spokenly.
Go to **AI Prompts**.
Right-click the prompt you want to use.
Choose **Copy Prompt ID** from the menu.
![Copy Prompt ID in Spokenly](https://spokenly.app/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fprompt_id.f2b5875c.avif&w=3840&q=75)
## [Behavior Notes](https://spokenly.app/docs/macos/deeplinks#behavior-notes)
  * A start deeplink is ignored if Spokenly is already recording or transcribing.
  * A toggle deeplink starts when idle and stops when already recording.
  * A switch deeplink only changes the active prompt; it does not start or stop recording.
  * Stop finalizes an active stream or recording; otherwise it does nothing.
  * If `prompt_id` is omitted, the main prompt is used.


[Agent Mode GuideTurn Spokenly into a voice assistant that can control apps, search, and automate tasks.](https://spokenly.app/docs/macos/agent-mode)
### On this page
[Supported Deeplinks](https://spokenly.app/docs/macos/deeplinks#supported-deeplinks)[Examples](https://spokenly.app/docs/macos/deeplinks#examples)[Find Your AI Prompt ID](https://spokenly.app/docs/macos/deeplinks#find-your-ai-prompt-id)[Behavior Notes](https://spokenly.app/docs/macos/deeplinks#behavior-notes)
