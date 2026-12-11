# Steam Achievement Hunter Privacy Notice

First published 5 December 2026 · Last updated 11 December 2026

This copy comes with the app. The version on our website is the one that applies if the two ever differ, and lists every earlier version.

This notice explains how Steam Achievement Hunter ("the app"), our free Windows app for Steam achievements, handles information. It sits under our main [Privacy Policy](https://pigeonstudios.co.uk/legal/privacy/), which covers our website, our Discord server, and anything you send us. The short version: the app doesn't send us anything. What it keeps stays on your PC, and what it sends goes straight from your PC to Steam or GitHub.

This version, for app version 1.3.0, adds idling games: the idle list and idle history the app keeps, the playtime and log files it reads from Steam on your PC (section 3), and the connection to Steam it keeps open while a game idles (section 4).

## 1. Who we are

The app is made by the sole trader who trades as Pigeon Studios ("we", "us", "our"), based in England. Email: pigeon@pigeonstudios.co.uk (put "Achievement Hunter privacy" in the subject). Our full details are on our [Trader Information](https://pigeonstudios.co.uk/legal/trader-information/) page.

## 2. The short version

- The app has no accounts, no ads, no analytics and no tracking, and it never sends anything to us.
- It never asks for, reads or stores your Steam password, and needs no Steam Web API key.
- It keeps your settings, backups and saved progress in one folder on your PC, which you can open, export or delete from Settings → Data.
- It talks to Steam (on your PC and on Steam's websites) to show and change your achievements, and to GitHub to check for updates once a day, which you can turn off, and to download one when you choose.

Because none of it reaches us, we don't hold or process personal data from the app, and we aren't the controller of the files it keeps on your PC: you are, and they never leave your control. Valve and GitHub are responsible for what they receive, under their own policies (section 5).

## 3. What the app keeps on your PC

Everything is in `%LOCALAPPDATA%\SteamAchievementHunter`:

| What | Why | How long |
|---|---|---|
| **Backups:** your Steam ID, and each game's achievements and stats, written before every save | So you can restore a game to how it was | The newest 20 for each game (you can choose 5 to 100 in Settings); older ones are deleted |
| **Saved progress:** how many achievements you have in each game, and each achievement's name, description, picture address, and whether and when you unlocked it | So your progress and statistics show straight away next time | Until you clear it in Settings → Data |
| **Your game list:** your Steam ID, and the games in your Steam library with their names, whether they have achievements, whether Steam lists them as multiplayer or VAC-protected, and how many achievements you have in each | So the app opens straight away next time, while it checks Steam for changes | Replaced each time the app reads your library; until you clear saved progress in Settings → Data |
| **Notes:** what you type in a game's Notes and guides tab | So they're there next time | Until you delete the text or the folder |
| **Goals:** the goals and lists you make on the Progress page, with the games and achievements in them | So you can follow your progress towards them | Until you delete a goal, or the folder |
| **Achievement percentages:** how many Steam players have each achievement, for each of your games | So the Progress page can show your rarest and easiest achievements without asking again | Replaced after 14 days; until you delete the folder |
| **The queue:** the games you've chosen to unlock several at once, and the results | So you can pause and carry on later | Until you start a new list |
| **Idle list:** your Steam ID, and the games you're idling with their names, the hours you set and the time idled so far | So idling can carry on the next time the app starts | Until you stop idling them |
| **Idle history:** how many minutes you idled each game on each day | So the History tab can show your hours idled | Until you clear saved progress in Settings → Data, or delete the folder |
| **Settings:** theme, language, safety choices, favourite games, the last game you opened, and when updates were last checked | So the app remembers your choices | Until you reset or delete them |
| **Pictures:** game and achievement pictures, and your Steam profile picture | So they load faster | Until you clear them in Settings → Data |

When you choose Update now, the new version is downloaded next to the app, in a file ending in `.download`, and checked against the checksum published with it. It then takes the app's place, and the old version is kept in a file ending in `.old` until the new one has started, when both files are deleted. If the check fails, the download is deleted and nothing changes.

If you export a report, export your achievements as CSV or JSON, save a progress card picture, or use Export everything, the file is saved where you choose. Saving a progress card also copies the picture to your clipboard, so you can paste it. The card shows your Steam name, profile picture, level and figures, so think before you post it.

The app also reads Steam's own files on your PC to list your games, see which account is signed in to Steam, and read the progress Steam has already stored. To offer people to compare with, it reads the names, account numbers and profile picture addresses that Steam keeps for your friends; it doesn't save them anywhere.

To show each game's playtime and to idle until a game reaches a total, the app reads the playtime Steam keeps for your account on your PC (`localconfig.vdf`). While it's idling, or with Pause while you play a game on, it reads Steam's log file (`logs\console_log.txt`) every second to see when you start or close a game, so idling can step aside. It keeps only the game numbers it needs, and only while it's running.

If you turn on achievement alerts (Settings → Tray), the app watches Steam's stats files on your PC while it's running and shows a Windows notification when one of your achievements appears in them. It never opens or touches the game to do this. If you turn on Start with Windows, the app adds itself to the programs Windows starts when you sign in, for your Windows account only; turning it off, or Reset settings, removes it.

Anyone who can use your Windows account may be able to read these files. Backups and exports contain your Steam ID, so don't post them in public.

To delete everything, turn off Start with Windows if you turned it on, then close the app and delete the folder above, along with any files you exported.

## 4. What the app sends, and to whom

The app connects only to these services, directly from your PC. Each one sees your IP address, like any website you visit.

- **The Steam program on your PC.** The app uses the copy of Steam that's already running and signed in. To read or change a game's achievements, it opens a connection to Steam as that game, so Steam may show you as playing the game, and add to your playtime. When you save, your changes go to Valve's servers, and others may see them (see the [Terms of Use](https://pigeonstudios.co.uk/legal/achievement-hunter-terms/#risks)). If your game details aren't public, reading your progress opens each game this way briefly, one at a time. Idling a game keeps a connection like this open for as long as it runs, so Steam shows you as playing it, counts the playtime, and tells Valve's servers as it would for the game itself.
- **Steam Community (steamcommunity.com).** To show your progress in every game without opening them, the app reads your public profile: your name and profile picture, your profile page (for your Steam level), your games list, and each game's achievements page. Steam sees which pages were read. This only works if your profile's game details are public; the app never signs in to do it.
- **Comparing with someone (steamcommunity.com).** On the Progress page's Compare tab you can pick a friend, or paste a link to someone's profile, to see the games you both have side by side. The app then reads that person's public Steam Community pages in the same way as yours: their profile, and the achievements page for each of your games. Their Steam ID is in each address, and Steam sees which pages were read. It only works if their game details are public. Nothing about them is saved: it's gone when you close the app or pick someone else.
- **Steam's public statistics (api.steampowered.com).** To show how many players have each achievement, the app asks Steam for each of your games' achievement percentages. Only the game's number is sent; no key, no sign-in, and nothing about your account, though Steam can see which games were asked about from your IP address.
- **Steam's picture servers (steamstatic.com).** To download game and achievement pictures. They see which pictures were asked for.
- **GitHub (api.github.com and github.com).** Once a day, and when you press Check now, the app asks GitHub for the newest version of the app. GitHub sees your IP address and the app's version, and nothing about your Steam account. You can turn the daily check off in Settings → Updates. When you choose Update now, the app downloads the new version and its checksum from the release page on GitHub, which hands the download to GitHub's own file servers. GitHub sees the same, and which version was downloaded. Nothing is downloaded or installed unless you choose Update now.
- **Links you open.** Buttons such as Guide, Open guides, Open profile, Website and Discord open the page in your web browser. A guide search puts the game, and the achievement name or the words you searched for, in the web address.

The app sends nothing to us, and to nobody else.

## 5. Valve and GitHub

Valve and GitHub decide for themselves what they do with what they receive, under their own policies, which we don't control:

- [Valve Privacy Policy](https://store.steampowered.com/privacy_agreement/)
- [GitHub General Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)

Downloading the app from GitHub is covered by GitHub's policy too.

## 6. If you contact us

If you email us, open an issue on GitHub, or ask for help in our Discord server, we see what you choose to send, and our main [Privacy Policy](https://pigeonstudios.co.uk/legal/privacy/) explains how we handle it. GitHub issues are public, so please don't include backups, your Steam ID or anything else private there; email us instead.

## 7. Children

The app doesn't collect anything from anyone, including children. Steam has its own age rules, and you must be allowed to use Steam to use the app.

## 8. Your rights

Under the UK GDPR you have rights over personal data that organisations hold about you, including to see, correct or delete it. Because the app doesn't send us anything, we hold nothing about you from it, but you can delete everything it keeps on your PC yourself (section 3). For information held by Valve or GitHub, contact them. If you've contacted us, our main [Privacy Policy](https://pigeonstudios.co.uk/legal/privacy/) explains your rights over what you sent and how to use them, and how to complain to the Information Commissioner's Office.

## 9. Changes to this notice

If the app starts handling information differently, we'll update this notice before releasing that version, change the "last updated" date, and say so in the app's release notes.

[Open on our website](https://pigeonstudios.co.uk/legal/achievement-hunter-privacy/)
