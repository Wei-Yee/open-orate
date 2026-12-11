# OpenOrate

> *to write, by speaking.*

An open-source macOS push-to-talk dictation app powered by **Google Gemini** — forked from the MIT-licensed open-source release of [Orate](LICENSE) (originally created by Lavish Thakkar).

It listens to your voice natively in every language you speak (including mixed-language / code-switched speech), cleans up filler words and punctuation via Gemini, and pastes the result directly into whatever text field you're typing in.

## Download & Install (macOS 15.0+, Apple Silicon & Intel)

1. Download **`OpenOrate.dmg`** from [GitHub Releases](https://github.com/Wei-Yee/open-orate/releases/latest).
2. Open the `.dmg` and drag **OpenOrate.app** into **Applications**.
3. Because this community build is ad-hoc signed (without a paid Apple Developer ID), run this once in Terminal to clear macOS Gatekeeper quarantine:
   ```bash
   xattr -cr /Applications/OpenOrate.app
   ```
4. Launch **OpenOrate** — onboarding will guide you through:
   - Microphone access
   - Accessibility permission (needed to paste transcribed text into other apps)
   - Adding your free [Google AI Studio](https://aistudio.google.com/apikey) Gemini API key

## What's Changed in This Fork

- **BYOK first**: Defaults to **Google AI Studio** (direct from your Mac to Google), plus **Vertex AI** and optional **Custom Endpoint** (for self-hosting the included `api/` Cloudflare Worker). Removed the hardcoded upstream cloud URL.
- **Configurable Gemini model**: Switch or type any Gemini model name directly in **Settings** (defaults to `gemini-3.1-flash-lite-preview`, with quick presets for `gemini-2.5-flash-lite` and `gemini-2.5-flash`).
- **Zero external dependencies**: Removed the broken upstream Sparkle feed; checks point cleanly to GitHub Releases.
- **Separate identity**: Uses `OpenOrate.app`, bundle ID `com.weiyee.openorate`, and its own Keychain/Application Support storage so it won't conflict with older installations.
- **One-click `.dmg` builds**: Automated Universal (`arm64` + `x86_64`) ad-hoc `.dmg` builds via GitHub Actions (`.github/workflows/macos-release.yml`).

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| Hold **Right Option (⌥)** | Start recording (configurable in Settings) |
| Release **Right Option (⌥)** | Stop recording, transcribe, and paste |
| **Esc** | Cancel the current transcription |
| **⌃⌘V** | Re-paste the last transcription |

## Build from Source

Requires Xcode on macOS (or trigger the **macOS Release** GitHub Action directly from the Actions tab):

```bash
git clone https://github.com/Wei-Yee/open-orate.git
cd open-orate
xcodebuild -project macos/orate.xcodeproj -scheme orate -configuration Release build
```

## License

MIT — see [LICENSE](LICENSE). Original work Copyright (c) 2026 Lavish Thakkar.
