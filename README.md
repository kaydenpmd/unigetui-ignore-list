# unigetui-ignore-list

[list.csv](list.csv) lists WinGet packages whose updates fail in UniGetUI, and packages that install their own updates. When you ignore a package's updates in UniGetUI, UniGetUI leaves the package out of Software Updates.

## Columns

| Column | What it holds |
| --- | --- |
| `manager` | UniGetUI's id for the package manager. Every row so far is `winget`. |
| `id` | The package's WinGet id. |
| `name` | The name UniGetUI shows. |
| `fails_when` | When the update fails. Empty for a package listed only because it installs its own updates. |
| `updates_itself` | `yes` when the vendor's own page says the app installs its own updates, or when the WinGet manifest sets `RequireExplicitUpgrade`, which [marks packages that upgrade themselves](https://github.com/microsoft/winget-pkgs/blob/f6b7df6581e253f3c13346891a15eab1a09db4ea/doc/manifest/schema/1.28.0/installer.md#L635-L639). |
| `error` | WinGet's error code and message, or UniGetUI's message, word for word. |
| `source` | Links to the WinGet manifests, vendor pages and source code behind the row, separated by spaces. |
| `checked` | The date the row was last confirmed. |

Rows whose `fails_when` starts with "when UniGetUI runs as administrator" don't apply to a UniGetUI that runs without administrator rights.

## Ignore a package in UniGetUI

In UniGetUI 2026.3.6:

- Right-click the package in Software Updates or Installed Packages and choose "Ignore updates for this package".
- To ignore several packages, select their checkboxes and click "Ignore selected packages" in the toolbar.
- The dialog for a failed update has an "Ignore updates for this package" button.
- "Manage ignored updates" in the toolbar shows the packages you ignored, and you can remove them there.

From a terminal, while UniGetUI is open:

```powershell
uniget package ignored add --manager winget --id Blizzard.BattleNet
```

`uniget package ignored list` lists the ignored packages, and `uniget package ignored remove` with the same options removes one. UniGetUI's installer adds `uniget` to PATH unless you clear "Add to PATH" during setup.

`uniget` sends each command to the UniGetUI that is running. A terminal without administrator rights can't reach a UniGetUI that runs as administrator, and `uniget` answers "The IPC API token is not available. Start UniGetUI and try again." Use the app in that case.

## Evidence

The failures come from one PC's UniGetUI history, Nov 16 to Dec 6, 2026. That PC runs UniGetUI 2026.3.6, WinGet 1.30.310 and Windows 11 Pro build 26300. A failure that happened once, or that had a cause outside the package such as a network error, isn't listed.

The `updates_itself` values come from the vendor pages and WinGet manifests in `source`.

## License

Copyright (C) 2026 kaydenpmd. The list is licensed under [GPL-3.0](LICENSE).
