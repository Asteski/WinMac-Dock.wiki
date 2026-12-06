## The Dock does not appear

Try the activation shortcut, **Ctrl+Alt+D** by default, or the tray's show command. You can also run the executable with `--show`.

If a fullscreen application is active, switch to the desktop and check **Exclusions > Fullscreen**. A Dock that is not allowed above that application can remain behind it even after a show command.

Check the selected display, Start dock hidden, and the visibility mode. If your shortcut was customized or disabled, launch the executable again to open Settings.

## Settings will not open or the app exits

Check that all files came from the same complete package. Do not replace only `WinMac.Dock.exe` or mix runtime files from different releases.

If startup still fails, read the latest log in `%LOCALAPPDATA%\WinMac\Dock`. Back up the configuration before trying a reset. See [Configuration and commands](https://github.com/Asteski/WinMac-Dock/wiki/Configuration-and-Commands).

## Windows asks for .NET

Published distribution packages are self-contained. Confirm that you extracted the complete release package for your architecture rather than using an executable from a development output folder.

## Dragging from Explorer does not pin anything

Check **Lock icon positions** and whether the Dock is running as administrator. Windows can block dragging from normal Explorer into an elevated Dock. Exit and run the Dock normally if elevation is unnecessary.

For removal by dragging, check the Shift requirement. When icon positions are locked, hold Alt to drag an item out.

## A running window is missing

Check these settings before re-pinning the application:

- **Show minimized applications only** can hide restored, unpinned windows.
- **Show items from all virtual desktops** controls other-desktop windows.
- **Process exclusion list** can filter a window by title, process name, or class.
- **Group windows** and **Combine dock icons with running applications** can merge several windows into a single item.

Pinned launchers and running-window items are different. See [Windows and thumbnails](https://github.com/Asteski/WinMac-Dock/wiki/Windows-and-Thumbnails).

## Thumbnails are missing or stale

Confirm **Show window thumbnails** is on. Application badges require a separate option; Explorer location badges also require badges to be enabled.

Some windows cannot supply usable captures in a particular state. The Dock can show fallback artwork and retry. Background refreshes are deferred while hidden behind a fullscreen app; reveal the Dock or leave fullscreen. If one fullscreen application needs normal background updates, add it to Fullscreen exclusions.

## Downloads, captures, or drives do not appear

Check that automatic pinning is enabled for that item, its maximum pin count, and unpin-after-opening. For captures, confirm Snipping Tool actually saved a file in the configured folder. For drives, confirm Windows still detects the connected device.

Changes made while the Dock reduces fullscreen background activity are reconciled when work resumes.

## Icons are blank or use fallback artwork

Check whether the target and custom light/dark icon files still exist. A moved application or a disconnected manually pinned drive can leave an unavailable target.

Re-select the icon in Properties, correct the target, or re-pin the application. Keep the published fonts, resources, SVGs, and runtime files with the executable.

## Screen-edge toggling is unavailable

Check whether the Dock shares its edge with the Windows taskbar. Move one of them or choose a different hide mode. Use the activation shortcut or tray commands in the meantime.

## The Dock does not appear in Task View

The option is off by default. Install and enable the **WinMac Dock Task View Bridge** Windhawk mod, enable **Show dock in Task View**, and check the status beneath it. Pinning the Task View module alone does not enable this behavior.

## Windows taskbar stays hidden

Turn **Hide Windows taskbar** off or exit the Dock normally. If a previous exit was interrupted, restart the Dock so its recovery logic can use the saved state, then disable the option or exit normally.

Keep `taskbar-visibility.json` until restoration is complete. If restoration fails, record the status shown in Settings and include it with your report.

## MSIX installation fails

Use the matching architecture and a signed package. Trust the certificate chain supplied with that release according to [Installation](https://github.com/Asteski/WinMac-Dock/wiki/Installation). An `-unsigned.msix` build is not a finished installer.

Include the exact App Installer error code when reporting a failure. The ZIP release provides an alternative way to run the same architecture without MSIX installation.

## Report a problem

Open an [issue](https://github.com/Asteski/WinMac-Dock/issues) with:

- Dock version, package type, and x64/ARM64 architecture.
- Windows build, display count, scaling, and Dock edge.
- Exact reproduction steps, expected result, and actual result.
- Relevant hide/grouping settings and any related Windhawk mods or taskbar tools.
- A screenshot or short recording, plus relevant log lines.

Review logs and settings before posting: they can contain local paths, application names, and window titles. A minimal reproduction is often more useful than a complete personal settings file.

## Delete confirmation does not appear

**Use Explorer's delete confirmation dialogue** follows Windows. If deletion confirmation is disabled in Windows, enabling the Dock option does not turn it back on. Check Windows' Recycle Bin properties. Confirmation when emptying the bin is configured separately.

## Automatic updates do not install

Automatic installation requires an installed NSIS or MSIX copy of 1.1.0 or later and the automatic-update option saved with **Apply** or **OK**. Portable copies and version 1.0.0 require manual updates. Close Settings and item editors so a downloaded update can proceed. All-users installations may need administrator confirmation.

Check the Dock log for download, verification, or installer failures. Use a matching package from Releases if a manual update is needed.

## A translation is incorrect

Language selection is experimental. Switch **General > Language > Dock display language**, apply, and restart to use another language. When reporting a translation issue, include the selected language and the affected setting.
