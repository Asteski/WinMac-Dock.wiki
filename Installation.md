## Requirements

WinMac Dock requires **Windows 11 build 22621 or newer**.

| Computer | Package architecture |
| --- | --- |
| Intel or AMD Windows PC | x64 |
| Windows on ARM device, including Snapdragon PCs | ARM64 |

Published packages are self-contained. You do not need to install .NET separately to run them. Keep all published runtime files with the executable.

Download packages from the project's [Releases](https://github.com/Asteski/WinMac-Dock/releases) page.

## Choose a package

| Format | Use it when | How to start |
| --- | --- | --- |
| NSIS Setup `.exe` | You want installation, shortcuts, maintenance, and an uninstaller | Run Setup and choose the installation scope |
| MSIX `.msix` | You want Windows package installation and removal | Trust the supplied signing chain, then open the matching package in App Installer |
| Portable `.zip` | You want to choose the application folder yourself | Extract the entire ZIP, then run `WinMac.Dock.exe` |

### NSIS installer

Setup supports installation for the current user or all users. Installing for all users requires administrator permission. Fresh installations select Start menu and desktop shortcuts by default.

The Dock stays closed after installation unless you choose the launch option or use `/RUN`. Running Setup again offers maintenance actions for an existing installation.

### MSIX package

Use a **signed** package matching your architecture. The distributed signing certificate is issued to **WinMac Dock** by **Asteski**. For packages using the supplied private signing chain, import `Asteski-Root.cer` into **Local Computer > Trusted Root Certification Authorities** before installation. Importing it requires administrator permission.

A developer build with `-unsigned` in its filename still needs signing before normal installation. The public `.cer` file alone cannot sign a package; signing requires the private key.

Remove an MSIX installation through Windows Settings.

### Portable ZIP

Extract the entire archive to a permanent folder and run `WinMac.Dock.exe`. Do not run the application from the ZIP viewer or copy only its executable.

Portable describes the application files. Settings and logs still use the current user's configuration folder, as described in [Configuration and commands](https://github.com/Asteski/WinMac-Dock/wiki/Configuration-and-Commands).

## Updating

Exit the Dock before replacing its files. Back up `settings.json` before changing installation formats or making a major upgrade.

For a portable update, extract the new package into a clean application folder. If startup was enabled and you move the application, turn **Run at startup** off and on from the new copy to update the registered path.

Existing settings are retained. New options receive their defaults when they are missing from older configurations; an update does not reset all preferences.

## Silent Setup and uninstall

These commands apply to **NSIS**, not MSIX. Run them from the download folder and substitute the actual installer filename.

```powershell
# Current-user installation, followed by launch.
& '.\WinMac-Dock-1.1.0-x64-Setup.exe' /S /RUN

# All-user installation; run with administrator permission.
& '.\WinMac-Dock-1.1.0-x64-Setup.exe' /S /Machine

# Show the supported installer options.
& '.\WinMac-Dock-1.1.0-x64-Setup.exe' /HELP

# Keep configuration and the startup task during silent uninstall.
& "$env:LOCALAPPDATA\WinMac\Dock\Uninstall.exe" /S /KEEP
```

The last example uses the default current-user installation path. Use the actual installed `Uninstall.exe` for a different scope or folder. Both Setup and the uninstaller also support `/?`.

By default, silent uninstall removes accessible user settings and their startup task. `/KEEP` retains both. Interactive uninstall lets you choose configuration retention.

## Automatic updates in 1.1.0

Installed NSIS and MSIX copies support **Download and install updates automatically** in **General > Version & updates**. It is off by default. Enable it and select **Apply** or **OK** to save the preference.

The Dock checks for a newer release matching its installation format and architecture, verifies the downloaded package, and waits until Settings and item editors are closed and the Dock is idle before handing installation to a helper. The Dock closes for installation and restarts afterward. All-users NSIS installations may show an administrator prompt; MSIX updates still require a trusted package signature.

Portable copies support update checking only: replace their complete application files manually while the Dock is closed. **Check for updates** checks release availability; **View release notes** opens the releases page.

Version 1.0.0 cannot automatically install an update. Install 1.1.0 manually first. Version 1.1.0 reads 1.0.0 settings and keeps saved choices; missing new settings receive defaults. Back up your settings before downgrading, because older versions may not understand new settings values.
