# Changelog

All notable changes to Steam Achievement Hunter are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html):

- **Major** versions change how the app works in a way you'd notice, such as where it keeps your files. Read the **Upgrade notes**.
- **Minor** versions add features.
- **Patch** versions fix bugs only.

## [1.4.2] - 2026-12-29

Find achievements by what they ask you to do.

### Changed

- Searching in Next easiest now looks in achievement descriptions too, not just the names of games and achievements.

## [1.4.1] - 2026-12-29

Fixes for saving: your idle list, progress found online, and JSON exports.

### Fixed

- Your idle list is saved again, instead of showing "The deserialization constructor for type 'Hunter.Core.IdleStore+A'..." and being forgotten when you close the app.
- Checking your progress online gets through your whole library, instead of stopping after about 20 games, and the counts it finds are saved for next time.
- Exporting your achievements as JSON works again.

## [1.4.0] - 2026-12-28

A clearer error screen that can get you a newer version when the app can't start.

### Added

- If the app can't start because something went wrong, it now checks for a newer version there too, and the error screen has a Check for updates button.

### Changed

- The error screen is clearer: what to do comes first, and the technical details sit in their own box with a copy button.

### Fixed

- Check for updates on the "This version of Steam isn't supported yet" screen now says when you're up to date, instead of seeming to do nothing.

## [1.3.1] - 2026-12-28

A fix for the library not loading after Steam's latest update.

### Fixed

- Your library loads again after Steam's late 2026 update, which changed how Steam stores its list of games. Before, the app stopped with "Could not find file ... appinfo.vdf".

## [1.3.0] - 2026-12-11

Idle your games so Steam counts the hours, with a target for each, a queue past Steam's 32 at once, and idling that steps aside when you play.

### Added

- **Idle**: a new switch at the top of the sidebar flips between Achievements and Idle. In Idle, click games in your list to have Steam count them as played, without opening them. Shift-click adds a range, and quick picks add games played under an hour, games never played, or your favourites.
- Set a target for each game, as hours idled or as its total on Steam, with +1 h, +5 h and +24 h buttons and a default for new games in Settings → Idle. A game stops by itself when it gets there.
- Steam counts 32 games at once; add more and they wait their turn.
- The idle list is kept when you quit, and can start again by itself, including with Start with Windows.
- Starting a game in Steam that's being idled hands over to the real game straight away, and idling carries on when you close it. You can also pause all idling while you play any game, or idle only between set times.
- The tray menu shows how many games are idling, with Open Idle, Pause and Stop all.
- The History tab shows hours idled this week, in total, and for your top games.
- Each game's playtime shows in the list while in Idle.

### Changed

- The Terms of Use and the Privacy Notice cover idling. Please read section 5 of the Terms on its risks before you idle a game.

## [1.2.2] - 2026-12-10

A small fix to the Progress page straight after the app opens.

### Fixed

- Straight after the app opens, the Progress page says it's still loading from Steam, instead of showing 0 for a moment.

## [1.2.1] - 2026-12-10

A small fix to clearing your saved progress, and an updated Privacy Notice.

### Fixed

- **Clear progress** in Settings → Data also clears the game list the app keeps for a quick start.

### Changed

- The Privacy Notice covers the game list kept for a quick start, and downloading updates from GitHub with **Update now**.

## [1.2.0] - 2026-12-10

The app can update itself, starts straight away with your library from last time, has a History tab of every unlock, and keeps hidden achievements blurred until you want to see them.

### Added

- **Update now** updates the app from inside it: it downloads the new version, checks it against the SHA-256 published with the release, puts it in place of the old one and restarts. Your settings and saved progress stay as they were. If it can't, for example when the app's folder can't be written to, it offers the download page instead. This works from this version on, so download this one as before.
- Instant start: after the first time, your library from last time shows straight away, while the app checks Steam for changes behind it.
- A **History** tab on the Progress page: a calendar of your last year, shaded by how many achievements you unlocked each day, and a timeline of every unlock with its date and time. Pick a day to see just that day.
- Hidden achievements you don't have yet are blurred until you point at them, so they don't spoil the game. You can turn this off in Settings → General.

### Fixed

- Achievement icons show for newer games. Steam no longer keeps their icons at the address the app used.
- Settings → Updates shows this version's release notes, instead of an empty heading.

## [1.1.0] - 2026-12-10

The loading screen says what it's reading, the update popup only shows when there's something new, and downloads carry their version.

### Added

- The loading screen shows what it's doing while it reads your library: connecting to Steam, reading its list of games, finding the ones you own, and reading your saved progress, with a bar for the long parts.

### Changed

- Your saved progress loads faster, because the files are read several at a time.
- The download's name now includes its version, such as `SteamAchievementHunter-1.1.0.exe`.
- Checking for updates only shows a popup when there's a newer version, with **Download**, **Dismiss** and **Don't show again**. Check now says "You're up to date" quietly under the version, and answers straight away when the Updates page has already checked.
- Popups stay where they open, in the middle of the window, instead of being dragged around.

### Fixed

- Start with Windows keeps working after you update, because the app points it at the file it was opened from.
- Check for updates no longer waits up to 15 seconds on a bad connection. It gives up after 8.

## [1.0.2] - 2026-12-06

Small touches: progress cards say where to get the app, and Home is spaced evenly.

### Changed

- Progress cards show where to get the app, pigeonstudios.co.uk, next to its name.

### Fixed

- On Home, the scan card and **Check it yourself** no longer touch.

## [1.0.1] - 2026-12-06

A tidier layout: the Progress page and Settings now use the whole window, and the Licence and Terms in the app match our website.

### Changed

- The Licence and the Terms of Use and Disclaimer, as updated on our website on 6 December 2026. The Licence now gives free advice services for Scotland, Wales and Northern Ireland too, and both say the app shows them in full, in English.
- The Progress page and every Settings tab now use the whole window, at any size. The completion bars scale to fit.
- Settings → Legal lists the documents as cards, each with its own icon.
- Settings → Credits shows the Pigeon Studios logo.

## [1.0.0] - 2026-12-06

The first release: see, sort and manage your Steam achievements across your whole library, with no sign-in.

### Highlights

- Your whole library and your progress straight away, read from Steam on your PC.
- **Next easiest**, **Goals**, **Statistics** and **Compare** with a friend on the Progress page.
- Safe by default: a viewer until you turn on editing, with a backup before every save.
- Achievement alerts while the app runs, without touching the game.
- 14 languages, dark and light themes.

### Added

- Your library, with each game's achievements, unlock dates and how many players have them.
- Progress for every game straight away, with no setup: read from Steam on your PC, then from your public Steam profile in the background. If your game details aren't public, the app notices (Steam then lists every achievement as locked) and keeps the progress from your PC instead of showing 0 everywhere.
- Editing achievements and stats, with a backup before every save and a check with Steam that the save worked.
- Achievements that count progress (like 0/8) can be unlocked too. Some games only let Steam unlock these once the count is full, so the app fills the count for you. Steam never locks them again, and the app says so.
- A Legal tab with the Licence, the Terms of Use and Disclaimer, the Privacy Notice and the third-party notices in full, the same as on pigeonstudios.co.uk. The welcome links to them too.
- A Safety tab in Settings. The app starts as a viewer: changing achievements needs Editing turned on, and changing stats needs Advanced editing too.
- Unlocking several games from a queue you can pause and continue. Multiplayer and VAC games are left out, and their own page warns you.
- Sorting, filters, favourites and links to guides.
- Dark and light themes, in 14 languages: English, German, Spanish, French, Italian, Polish, Brazilian Portuguese, Russian, Ukrainian, Turkish, Simplified Chinese, Traditional Chinese, Japanese and Korean. On first run the app uses Windows' language if it has it. Changing the language takes effect straight away, including numbers, dates and the font for Chinese, Japanese and Korean, and every message from Steam is translated.
- **Help translate** in Settings → Credits, for anyone who spots something that reads oddly. Translators who help are listed there.
- A link on Home to your Steam profile, so you can check your progress there yourself.
- A profile header on Home: your picture, name and Steam level, achievements unlocked, average completion, perfect games and games in progress.
- A Progress page. **Statistics** shows your unlocks by month, how far through your games you are, and your rarest achievements. **Next easiest** lists the locked achievements the most players have, across all your games, with a search and filters for installed games and how far through a game you are.
- A **Notes and guides** tab in each game: your own notes, saved as you type, and Steam's guides for the game with a search.
- **Goals** on the Progress page: finish a game, unlock a number of achievements this week, month or year (optionally only rare ones), or your own list of achievements from any games. Add to them with **Make it a goal** on a game, or **Add to a list** on selected achievements and in Next easiest.
- **Compare** on the Progress page: pick a friend, or paste a profile link, and see the games you both have side by side, with each game's achievements in two columns. Their game details need to be public.
- **Achievement alerts**: a Windows notification when you unlock an achievement while the app is running, read from Steam's files on your PC without touching the game. Optionally keep the app in the tray when you close it, and start it with Windows. Opening the app again brings back the one already running.
- Export every achievement the app knows about to CSV or JSON, and save a **progress card** picture to share (it's copied too, so you can paste it into a chat).
- A new loading screen showing each real step, your Steam name and picture, and a clear fix when something's wrong: Get Steam, Open Steam (the app carries on by itself once Steam is ready), Check for updates, or Try again and Copy details.
- A daily check for new versions, which you can turn off in Settings.
- New settings: start on Home or the last game, dates and numbers like the language or like Windows, how many backups to keep, and the pause between queued games.
- Settings tabs for Steam (your account, whether your game details are public, check progress again), Data (backups per game, clear pictures or progress, export everything, reset settings), Updates (with these release notes) and Credits.
- The trophy-and-crosshair logo, sharp at every size, with a simpler version for small icons.

[1.4.2]: https://github.com/pigeon-studios-uk/steam-achievement-hunter/releases/tag/v1.4.2
[1.4.1]: https://github.com/pigeon-studios-uk/steam-achievement-hunter/releases/tag/v1.4.1
[1.4.0]: https://github.com/pigeon-studios-uk/steam-achievement-hunter/releases/tag/v1.4.0
[1.3.1]: https://github.com/pigeon-studios-uk/steam-achievement-hunter/releases/tag/v1.3.1
[1.3.0]: https://github.com/pigeon-studios-uk/steam-achievement-hunter/releases/tag/v1.3.0
[1.2.2]: https://github.com/pigeon-studios-uk/steam-achievement-hunter/releases/tag/v1.2.2
[1.2.1]: https://github.com/pigeon-studios-uk/steam-achievement-hunter/releases/tag/v1.2.1
[1.2.0]: https://github.com/pigeon-studios-uk/steam-achievement-hunter/releases/tag/v1.2.0
[1.1.0]: https://github.com/pigeon-studios-uk/steam-achievement-hunter/releases/tag/v1.1.0
[1.0.2]: https://github.com/pigeon-studios-uk/steam-achievement-hunter/releases/tag/v1.0.2
[1.0.1]: https://github.com/pigeon-studios-uk/steam-achievement-hunter/releases/tag/v1.0.1
[1.0.0]: https://github.com/pigeon-studios-uk/steam-achievement-hunter/releases/tag/v1.0.0
