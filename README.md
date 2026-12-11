# AI Fuel Bar

> Your AI usage, right in the Mac menu bar.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![macOS](https://img.shields.io/badge/macOS-12.0+-blue.svg)](https://www.apple.com/macos/)

AI Fuel Bar is a small macOS menu bar app that shows how much of your Claude usage
you have left, like a fuel gauge. Support for ChatGPT and Gemini is planned.

> Not affiliated with Anthropic, OpenAI or Google.

## Features

- Session (5-hour) and weekly (7-day) usage at a glance
- Color-coded menu bar icon (green / yellow / red)
- Notifications at 25%, 50%, 75% and 90% usage
- Cmd+U to open the popup from anywhere
- Menu bar only, no Dock icon

## Set up

1. Go to [claude.ai/settings/usage](https://claude.ai/settings/usage)
2. Open Developer Tools (`Cmd+Option+I`) → **Network** tab
3. Refresh the page and click the **usage** request
4. Copy the full **Cookie** value from the Request Headers and paste it into the app

![Setup Guide](setup-guide.png)

> Your cookie gives access to your Claude account. Keep it private.

## Build from source

Requires Xcode (or the Xcode Command Line Tools).

```bash
cd app
./build.sh
```

The app is built into `app/build/AIFuelBar.app` and signed ad-hoc, which is enough
to run it on your own Mac.

## Roadmap

- [ ] Store the cookie in the macOS Keychain
- [ ] Provider architecture for ChatGPT and Gemini

See [CHANGELOG.md](CHANGELOG.md) for release notes.

## Credits

Inspired by and built on [ClaudeUsageBar](https://github.com/Artzainnn/ClaudeUsageBar),
released under the MIT License.
