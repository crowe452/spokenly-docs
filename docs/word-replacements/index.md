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
Word ReplacementsRegular Expressions (advanced)
# Word Replacements
Automatically swap words and phrases in your transcripts after recording.
Copy Page
Open
Word Replacement applies after transcription, automatically swapping words and phrases in your transcripts. Navigate to **General** settings and click **Word Replacements** to add your rules.
To improve recognition accuracy, see [Dictionary](https://spokenly.app/docs/custom-dictionary).
![Word Replacements dialog](https://spokenly.app/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fword_replacements.e3ff3b94.avif&w=3840&q=75)
Each replacement has an **Original** field (what to find) and a **Replacement** field (what to substitute). Matching is case-insensitive and respects word boundaries.
**Examples:**
  * `colour` → `color` (spelling normalization)
  * `Eric` → `Erick` (name correction)
  * `air pods` → `AirPods` (brand formatting)
  * `gonna` → `going to` (informal speech)


## [Regular Expressions (advanced)](https://spokenly.app/docs/word-replacements#regular-expressions-advanced)
Enable **Use Regular Expression** to match patterns instead of literal text. The Original field accepts standard regex syntax, and the Replacement field supports capture group references (`$1`, `$2`, etc.).
**Examples:**
  * `\b(yea|yeah|ya)\b` → `yes` (normalize informal variants)
  * `\b(um|uh|er)\b` → (empty) (remove filler words)
  * `\b(ok|okay|Ok)\b` → `OK` (unify spelling variants)


## [Timing (Before/After AI)](https://spokenly.app/docs/word-replacements#timing-beforeafter-ai)
If you have AI prompts configured, each replacement shows a timing option:
Timing| When it runs  
---|---  
Run Before AI Prompt| Replacement applied to raw transcript before AI processing  
Run After AI Prompt| Replacement applied to AI output  
Both| Runs before and after AI processing  
Use **Before AI** when you want the AI to see the corrected text. Use **After AI** for final formatting that shouldn't affect AI behavior.
[DictionaryImprove transcription accuracy with custom vocabulary.](https://spokenly.app/docs/custom-dictionary)[Local Only ModeKeep all transcription on-device by disabling internet access and using local models.](https://spokenly.app/docs/local-only-mode)
### On this page
[Regular Expressions (advanced)](https://spokenly.app/docs/word-replacements#regular-expressions-advanced)[Timing (Before/After AI)](https://spokenly.app/docs/word-replacements#timing-beforeafter-ai)
