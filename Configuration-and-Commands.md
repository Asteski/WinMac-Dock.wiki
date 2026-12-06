## Application commands

Run a command against the installed executable. Quote the full path when it contains spaces.

```powershell
& 'C:\Path\To\WinMac.Dock.exe' --settings
```

| Command | Purpose |
| --- | --- |
| `--startup` | Start normally using the saved startup behavior |
| `--show` | Show the Dock |
| `--hide` | Hide the Dock |
| `--toggle` | Toggle Dock visibility |
| `--settings` | Open or activate Settings |
| `--about` | Open the About window |
| `--reload` | Reload the saved settings |
| `--elevate` | Request an elevated restart through Windows UAC |
| `--exit` | Exit the Dock |
| `--sync-startup` | Repair sign-in task registration from the saved startup preference |

A second launch without arguments opens Settings. Supported interactive commands are forwarded to an existing instance for the current user and session. `--sync-startup` performs its startup-registration repair separately.

Showing the Dock does not override fullscreen layering permissions. If it remains behind a fullscreen app, configure that app in [Fullscreen exclusions](https://github.com/Asteski/WinMac-Dock/wiki/Visibility-and-Fullscreen).

## Startup

**General > Run at startup** registers a per-user Task Scheduler logon task named **WinMac Dock**, in the WinMac task folder. It does not configure a startup delay.

If you move a portable installation, update startup registration from the new application path. Turning Run at startup off and back on is the simplest route. `--sync-startup` can repair registration from the preference already saved on disk; it does not enable startup when that preference is off.

**Always run as administrator** takes effect after restarting. **Restart WinMac Dock as administrator** requests a one-time elevated restart. Windows UAC can require confirmation.

## Files and locations

Open the configuration folder from Settings, or enter this path in Explorer:

```text
%LOCALAPPDATA%\WinMac\Dock
```

| File | Purpose |
| --- | --- |
| `settings.json` | Settings, pins, display layouts, and remembered item preferences |
| `settings.json.bak` | Backup produced when an existing settings file is replaced |
| `WinMac.Dock.log` | Current diagnostic log |
| `WinMac.Dock.old.log` | Previous rotated log |
| `taskbar-visibility.json` | Recovery information for Windows taskbar visibility and configuration |

Settings saves replace the active file atomically and preserve a backup. Each log is limited to approximately 1,000 physical lines, with the older rotated backup replaced on the next rotation.

Portable installations also use this per-user configuration directory. Copying or replacing application binaries does not by itself reset preferences.

## Back up or restore settings

1. Exit the Dock, including closing its Settings window.
2. Copy `settings.json` to your backup location.
3. To restore, preserve the current settings file first, then copy the backup to `settings.json`.
4. Start the Dock and check paths, display selection, and custom icons.

Backing up the whole configuration folder preserves more recovery context. When moving settings to another computer, custom file paths and applications may need adjustment.

## Reset settings without losing the old file

With the Dock closed, rename `settings.json` to a filename you can recognize, then launch the Dock to create a fresh configuration. Restore the renamed file if you want to undo the reset.

Do not remove taskbar recovery data merely to reset appearance. If Windows taskbar hiding is active, disable it or exit normally first so the saved taskbar state can be restored.

Prefer the Settings UI to editing JSON. If you edit manually, keep a backup and close the Dock first; it can otherwise save over your changes. Labels and JSON property names do not always match.

## Language and upgrades

Choose **Dock display language** under **General > Language**, apply the change, and restart the Dock. The 22-language selection matches PowerToys. Translations are experimental and may be incomplete or inaccurate.

Version 1.1.0 can read settings saved by 1.0.0. Saved choices are preserved and missing options receive defaults. Keep a backup before downgrading: a 1.1.0 configuration can contain values that 1.0.0 does not recognize.

**View release notes** sits beside **Open configuration folder** on the General page. See [Installation](https://github.com/Asteski/WinMac-Dock/wiki/Installation#automatic-updates-in-110) for installer and portable update behavior.
