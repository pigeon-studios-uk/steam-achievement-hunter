<p align="center"><img src=".github/banner.png" alt="Steam Achievement Hunter" width="100%"></p>

# Steam Achievement Hunter

A free Windows app that pulls your whole Steam library into one place: your stats, every game's achievements, and the quick wins to go for next. No sign-in, no keys.

**[Download the latest version](https://github.com/pigeon-studios-uk/steam-achievement-hunter/releases/latest)** · [Website](https://pigeonstudios.co.uk/) · [What's new](https://github.com/pigeon-studios-uk/steam-achievement-hunter/blob/main/CHANGELOG.md)

## What it does

- **Your library, at a glance.** Every game with its achievements, unlock dates and how many players have each one. Progress fills in straight away, with no setup.
- **Statistics.** Your unlocks month by month, how far through your games you are, and your rarest achievements.
- **Next easiest.** The locked achievements the most players already have, across all your games, so there's always an obvious next step.
- **Goals and lists.** Make a game a goal, set a target for the week, month or year, or build your own list of achievements to chase.
- **Compare with a friend.** Put your games side by side with any public Steam profile.
- **Achievement alerts.** A Windows notification when you unlock something while the app is running.
- **Export and share.** Everything to CSV or JSON, and a progress card picture to post.
- **Dark and light themes, in 14 languages.**

## Safe by default

The app starts as a viewer and changes nothing without you. To change achievements, turn on **Editing** in Settings → Safety; stats also need **Advanced editing**. Every change is backed up first and checked with Steam afterwards. Multiplayer and VAC games are left out of the queue and warn you on their own page.

Some games and achievement sites may penalise edited achievements. Use editing at your own risk, and leave VAC games alone.

## Install

You need Windows 10 or 11 (64-bit) with Steam installed, running and signed in.

1. Download `SteamAchievementHunter.exe` from the [latest release](https://github.com/pigeon-studios-uk/steam-achievement-hunter/releases/latest). It's a single file: nothing to install.
2. Run it. The app isn't code-signed, so Windows SmartScreen may say it "protected your PC": choose **More info**, then **Run anyway**.

To check your download, compare its SHA-256 with the one on the release page (and in `SteamAchievementHunter.exe.sha256`). In PowerShell:

```powershell
Get-FileHash .\SteamAchievementHunter.exe -Algorithm SHA256
```

The app tells you when there's a new version (once a day; you can turn it off in Settings).

## Help and translations

- Questions and ideas: [GitHub Discussions](https://github.com/orgs/pigeon-studios-uk/discussions) or [pigeonstudios.co.uk/support](https://pigeonstudios.co.uk/support/).
- Something reads oddly in your language? Help translate on [Crowdin](https://crowdin.com/project/steam-achievement-hunter). Translators are credited in the app.
- Found a security problem? Please report it privately, as the [security policy](https://github.com/pigeon-studios-uk/.github/blob/main/SECURITY.md) explains.

## Licence and legal

Steam Achievement Hunter is free, but it isn't open source: this repository holds the releases, not the source code. It's licensed to you under the [Free App Licence](https://pigeonstudios.co.uk/legal/app-licence/) (short version in [LICENSE.md](https://github.com/pigeon-studios-uk/steam-achievement-hunter/blob/main/LICENSE.md)). See also the [Terms of Use and Disclaimer](https://pigeonstudios.co.uk/legal/achievement-hunter-terms/), the [Privacy Notice](https://pigeonstudios.co.uk/legal/achievement-hunter-privacy/) and the [third-party notices](https://github.com/pigeon-studios-uk/steam-achievement-hunter/blob/main/THIRD-PARTY-NOTICES.md).

Get the app only from this page or [pigeonstudios.co.uk](https://pigeonstudios.co.uk/). To share it, share the link, not the file.

Not affiliated with or endorsed by Valve. Steam is a trademark of Valve Corporation.

© Pigeon Studios
