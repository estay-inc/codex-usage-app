# Codex Usage App

<p align="center">
  <img src="Resources/AppIcon.svg" width="128" alt="Codex Usage App icon">
</p>

An unofficial, open-source macOS menu bar utility that shows how much of your
total Codex limit remains.

[日本語 README](README.ja.md)

<p align="center">
  <a href="https://github.com/estay-inc/codex-usage-app/releases/latest/download/Codex-Usage-App.dmg"><strong>Download for macOS (.dmg)</strong></a>
</p>

![macOS](https://img.shields.io/badge/macOS-13%2B-black)
![Swift](https://img.shields.io/badge/Swift-6-orange)
![License](https://img.shields.io/badge/license-MIT-blue)

## What it does

- Shows the remaining total limit as a percentage in the menu bar.
- Shows today's consumption and the 5-hour limit, when available, in the
  details menu.
- Displays used percentage, reset time, plan, and last update time.
- Refreshes automatically every two minutes.
- Supports launching at login through macOS `SMAppService`.
- Switches the app UI automatically between English and Japanese based on the
  macOS language setting.
- Keeps up to 48 hours of usage history locally; there is no analytics or
  developer-operated backend.

## In the menu bar

<p align="center">
  <img src="docs/images/usage-details.png" width="255" alt="Codex Usage App usage details menu">
</p>

- `82%` in the menu bar means 82% of the total limit remains.
- Click the percentage to see today's usage, the 5-hour limit when available,
  reset times, your plan, and the last update time.
- Daily usage uses your Mac's local time. Without a reliable midnight
  baseline, the app shows only the usage it could observe.

## Requirements

- macOS 13 or later.
- Apple Silicon or Intel Mac.
- One of the following installed and signed in:
  - ChatGPT/Codex desktop app, or
  - Codex CLI.

The app talks to the local [Codex App Server](https://learn.chatgpt.com/docs/app-server)
and calls the documented `account/rateLimits/read` method. It never reads or
stores your ChatGPT tokens itself.

## Install a release

1. Download and open [Codex-Usage-App.dmg](https://github.com/estay-inc/codex-usage-app/releases/latest/download/Codex-Usage-App.dmg).
2. Open the DMG, then open `Codex Usage.app`.
3. Click **Move and Open** when the app asks to move itself to `/Applications`.
4. If macOS blocks an unsigned community build, Control-click the app in Finder
   and choose **Open** once.
5. Optionally enable **Launch at Login** from the menu.

Community release builds are ad-hoc signed, not Apple-notarized.

## Build from source

Xcode is not required; the Swift toolchain included with Xcode Command Line
Tools is sufficient.

```bash
git clone https://github.com/estay-inc/codex-usage-app.git
cd codex-usage-app
./scripts/build.sh
open "build/Codex Usage.app"
```

Create a universal binary and ZIP package:

```bash
ARCHS=universal PACKAGE=1 ./scripts/build.sh
```

Create the DMG used for GitHub Releases:

```bash
ARCHS=universal DMG=1 ./scripts/build.sh
```

Run the live usage test on a Mac already signed in to Codex:

```bash
CODEX_USAGE_LIVE_TEST=1 ./scripts/test.sh
```

If Codex is installed in a custom location, set `CODEX_PATH` to the absolute
path of the executable before launching the app.

## Privacy

See [PRIVACY.md](PRIVACY.md). To calculate daily consumption, the app keeps
only the last 48 hours of timestamps and usage percentages in macOS
`UserDefaults`. The app starts the locally installed Codex App Server, which
communicates with OpenAI under the user's existing account and OpenAI terms.

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md)
and [SECURITY.md](SECURITY.md).

## License and trademark notice

The source code in this repository is licensed under the [MIT License](LICENSE).

This project is unofficial and is not affiliated with, endorsed by, or
sponsored by OpenAI. Codex, ChatGPT, OpenAI, and related marks are trademarks of
OpenAI. This project does not include OpenAI logos or bundle OpenAI software.
Codex itself is available separately from OpenAI under the
[Apache-2.0 License](https://github.com/openai/codex).
