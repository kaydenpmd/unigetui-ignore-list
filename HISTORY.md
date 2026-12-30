# History

## 5 Dec 2026: the list starts

The owner asked for it on 5 Dec 2026, in these words: "can we make a public list of apps that will fail to update with unigetui/have their own auto-update etc for other people to ignore? like stick it on github probably".

The rows come from UniGetUI's operation history on the owner's PC. It holds 636 operations from 16 Nov to 6 Dec 2026 UTC, after dropping 268 duplicate records that the reinstall on 4 Dec left in both the old and the new history file. From 4 Dec, UniGetUI 2026.3.6 ran as administrator from a scheduled task. Before that it ran as the user and raised a UAC prompt for each update.

What failed, and why:

- Battle.net Setup failed 66 times with 0x8A15005F, "This package requires an install location". Its manifest sets `InstallLocationRequired: true`, and UniGetUI passes no location. 34 more attempts ended at a canceled UAC prompt. It never updated.
- AltServer failed 55 times with 0x8A150110. Its manifest depends on Apple.iTunes and Apple.iCloud. winget tried to install iCloud (Legacy) 7.21.0.23, and that installer exited with 1603. 33 more attempts ended at a canceled UAC prompt. It never updated.
- OBS Studio failed 22 times with 0x8A150111, "Files modified by the installer are currently in use by a different application", and 7 times with 0x8A150006, "Installer failed with exit code: 6". The 33.0.0 manifest maps exit code 6 to `packageInUseByApplication`. The 33.0.1 and 33.0.3 manifests don't map it. 20 more attempts failed with 0x80070020 while another install held winget's queue, and 34 ended at a canceled UAC prompt. It never updated.
- Spotify failed 25 times at UniGetUI's own check, "This package cannot be installed from an elevated context. Please run UniGetUI as a regular user and try again." Its manifest sets `ElevationRequirement: elevationProhibited`. UniGetUI's `WinGetPkgOperationHelper` refuses such a package while UniGetUI runs as administrator. It updated once from a copy of UniGetUI running as the user.
- Antigravity failed 5 times as administrator with "Installer failed with exit code: 2". Its manifest has `Scope: user`. It updated twice from a copy running as the user.
- yt-dlp, FFmpeg for yt-dlp and Vale failed with 0x8A15007D, "The requested operation is not permitted from an administrator context on packages installed within the user scope." All three are portable packages installed for one user.
- Microsoft Edge, Discord and Epic Games Launcher were ignored on that PC from Aug 2025, so the history has no attempts for them. Discord's manifest sets `RequireExplicitUpgrade: true`, which `winget upgrade --all` honors. UniGetUI's source has no reference to that field.

Left out:

- Adobe Acrobat Pro failed twice on 18 Nov with 0x8A15002B, "No available upgrade found." The cause isn't known.
- One-off failures, each of which cleared or has a cause outside the package:
  - 0x80072EFE network errors.
  - Canceled UAC prompts on packages that later updated.
  - 0x80070020 while Antigravity's installer held winget's queue for 21 hours.
  - One exit code 1 from Git's installer.
  - 0x8A150011 hash mismatches on AIDA64 that cleared after the manifest changed.
  - Exit code 3010 from Epic Online Services' uninstaller, which asks for a restart.

## 5 Dec 2026: vendor pages, three more rows and the README

Claude read each vendor page in the desktop app's built-in browser on 5 Dec 2026:

- Microsoft's "Microsoft Edge update settings" says Edge updates itself by default when it restarts.
- Epic's "Epic Games Updater" page says the Epic Games Updater delivers automatic updates to the legacy Epic Games Launcher. Epic's page "What is the Epic Games Launcher Preview?" says the rebuilt launcher has been a download since 14 Oct 2026 and calls the old one the legacy Epic Games Launcher. The WinGet package `EpicGames.EpicGamesLauncher` installs the old launcher, EpicInstaller-20.3.3.msi, with a release date of 24 Sep 2026 in its manifest.
- Adobe's "Set Acrobat update preferences", last updated 23 Sep 2025, says "Automatically install updates" is on by default on Windows.
- Discord's patch notes of 7 Oct 2025 say the Windows client now waits to update itself until a release is mandatory or the client falls several versions behind.
- Spotify's page "Updating your Spotify app" says a blue dot appears in the desktop app when an update is available. The user then installs it with "Update Spotify now". Spotify's `updates_itself` is empty, because the page doesn't say the app installs updates by itself.
- OBS's "Launch Parameters" page lists `--disable-updater`, which turns off the built-in updater on Windows and macOS, but says nothing about that updater installing updates by itself. OBS's `updates_itself` is empty for that reason.
- No Blizzard page about Battle.net's own updates turned up.

The manifest schema in winget-pkgs, version 1.28.0, says `RequireExplicitUpgrade` marks packages that upgrade themselves, and `winget upgrade --all` skips them by default. Discord's manifest sets it.

These rows came in because each app updates itself:

- Microsoft Edge and Epic Games Launcher, which the owner had ignored since Aug 2025.
- Adobe Acrobat Pro, which "Left out" above lists. UniGetUI's two attempts on 18 Nov failed with 0x8A15002B, for a reason still unknown. UniGetUI never updated it, and it's at 26.003.22110 now, the version UniGetUI tried to install.

Other changes to `list.csv`:

- Discord's row links to the patch notes as well as the manifest.
- Spotify's link into UniGetUI's code now points at the commit of the tag `v2026.3.6`, lines 560 to 571. The code there matches the commit linked before, which is 14 commits newer.
- AltServer's `fails_when` names WinGet the way Microsoft and UniGetUI write it.
- The rows are sorted by name.

The README's steps come from UniGetUI's source at the tag `v2026.3.6`:

- "Ignore updates for this package" is in the right-click menu of Software Updates and Installed Packages, in `SoftwareUpdatesPage.cs` and `InstalledPackagesPage.cs`.
- "Ignore selected packages" and "Manage ignored updates" are toolbar buttons on both pages.
- The dialog for a failed operation has an "Ignore updates for this package" button, in `OperationFailedDialog.axaml.cs`.
- `UpgradablePackagesLoader.IgnoreUpdatesAsync` takes an ignored package out of Software Updates.
- `docs/CLI.md` documents `uniget package ignored list`, `add` and `remove`, and the installer's "Add to PATH" option.

The README says the administrator rows don't apply to a UniGetUI that runs without administrator rights. On the owner's PC, copies of UniGetUI that ran as the user updated yt-dlp once, FFmpeg for yt-dlp once, Spotify once and Antigravity twice. No such copy tried Vale.

By 05:11 UTC on 6 Dec the history held 642 operations. The 6 new ones are the hourly failures of Battle.net Setup, Vale and AltServer.

The About text for GitHub, for when the repository is created: "WinGet packages whose updates fail in UniGetUI, and packages that install their own updates, for UniGetUI users to ignore."

## 6 Dec 2026: the repository goes public

The owner said "Publish it" on 6 Dec 2026. Claude created kaydenpmd/unigetui-ignore-list as a public repository on GitHub, with the About text above and the topics `unigetui` and `winget`, and pushed the first commit. The owner had been offered a CC0 license and published without one, so the repository has no license file.

The owner's global CLAUDE.md now gives "Artifacts look like iOS pages" the version 26 Nov 2026, so its line under "Checked against" says so. The repository still has no artifacts.

## Dec 29, 2026: GPL-3.0, and the rules since Dec 5

The owner chose a license for all their public repositories: "i want gpl-3.0 i think for everything. use kaydenpmd, and then my government name where necessary". This one got `LICENSE`, which is GPL-3.0's own text word for word, and a License section at the end of the README.

The same change brought the repository up to the rules that are newer than its last check. The dates in README.md and CLAUDE.md became American, 33 of them. No spelling had to change. CLAUDE.md's "Checked against" has the rest.
