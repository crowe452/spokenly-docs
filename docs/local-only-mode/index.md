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
Local Only ModeCommon Setup
# Local Only Mode
Keep all transcription on-device by disabling internet access and using local models.
Copy Page
Open
![Local Only Mode interface](https://spokenly.app/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Finterface.0d78f87b.avif&w=3840&q=75)
**Local Only Mode** blocks all internet connections for extra privacy. With local models, Spokenly already keeps your audio on your device; this mode adds another layer by disabling all network activity. If you select an online model, transcription fails because network requests are blocked. Many users pair Local Only Mode with a local Whisper model for completely private transcription.
## [Common Setup](https://spokenly.app/docs/local-only-mode#common-setup)
### Install a Local Model
Install a Whisper model and run it locally on your Mac.
### Enable Local Only Mode
Turn on Local Only Mode in Spokenly to block all network access.
### Transcribe Privately
Start dictating—your audio and text never leave your device.
## [Benefits](https://spokenly.app/docs/local-only-mode#benefits)
  * Ideal when you need enhanced privacy.
  * Safe for sensitive information.
  * Guarantees that no data leaves your device.


## [Technical Details](https://spokenly.app/docs/local-only-mode#technical-details)
Local Only Mode allows connections to `localhost`, so locally hosted models work without restriction. For example, you can use [Speaches](https://github.com/speaches-ai/speaches) or similar services. Deploy local text models (LLMs) and dictation models (Whisper), and Spokenly communicates exclusively with these local endpoints.
## [FAQ](https://spokenly.app/docs/local-only-mode#faq)
### What's the difference if I only use local models anyway?
### Does Spokenly store my audio when using cloud models?
[Word ReplacementsAutomatically swap words and phrases in your transcripts after recording.](https://spokenly.app/docs/word-replacements)[Whisper PromptingKeep prompts concise so Whisper spells names, brands, and jargon correctly.](https://spokenly.app/docs/whisper-prompting)
### On this page
[Common Setup](https://spokenly.app/docs/local-only-mode#common-setup)[Benefits](https://spokenly.app/docs/local-only-mode#benefits)[Technical Details](https://spokenly.app/docs/local-only-mode#technical-details)[FAQ](https://spokenly.app/docs/local-only-mode#faq)
![Local Only Mode interface](https://spokenly.app/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Finterface.0d78f87b.avif&w=828&q=75)
