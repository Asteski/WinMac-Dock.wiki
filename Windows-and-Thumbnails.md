# Windows and thumbnails

## Pinned launchers and running windows

Pinned applications remain available when closed. Unpinned window items appear while their windows qualify for the Dock's running-window list.

**Combine dock icons with running applications** merges matching running windows with their pinned launcher. Turn it off to keep pinned icons as launchers and display open windows separately.

**Group windows of the same application** controls whether multiple windows share an application item. It is independent of combining pinned and running items.

For grouped applications, **When clicking an app with multiple windows** offers:

- **Show window list** to choose a window.
- **Activate last used window** to return to the most recently used window.
- **Cycle windows** to move through its windows.

Context menus expose window actions appropriate to the application and number of windows. Some system components use specialized menus instead of ordinary window lists.

## Minimize to Dock

**Minimize to dock** supplies Windows with a matching Dock icon's minimize/restore destination. Windows still controls the animation style.

**Show minimized applications only** requires Minimize to dock. It filters unpinned windows so they appear only while minimized. Pinned launchers remain visible. Where Windows permits it, minimized windows can be removed from the Windows taskbar until restored.

If an application disappears after you restore it, check this setting before treating the behavior as a lost pin.

## Window thumbnails

Under **Appearance > Window thumbnails**, **Show window thumbnails** replaces eligible separate window artwork with captured previews. A fallback app icon can appear while capture is unavailable.

| Option | Purpose |
| --- | --- |
| Window thumbnail corners | Dynamic, Rounded, or Squared; Dynamic follows the Dock's corner setting |
| Show app badges on window thumbnails | Overlay the owning application's icon |
| Use Explorer location icons on window thumbnails | Use a folder, drive, or location icon for Explorer previews |

Explorer location badges require thumbnail badges. Preview availability also depends on the window, its state, and Windows capture support. Fullscreen background reduction can defer refreshes while the Dock is hidden; see [Visibility and fullscreen](https://github.com/Asteski/WinMac-Dock/wiki/Visibility-and-Fullscreen).

## Virtual desktops and Task View

By default, running windows from other virtual desktops are filtered out. **Show items from all virtual desktops** includes them and also affects minimized-only filtering. Pins remain available independently of which desktop owns a window.

**Show dock in Task View** is off by default and requires the **WinMac Dock Task View Bridge** Windhawk mod. This is different from pinning the Task View module: the module opens Task View without requiring that bridge.

## Exclude running windows

Use **Exclusions > Process exclusion list** to filter by **Window title**, **Process name**, or **Class name**. Separate entries in a field with semicolons.

| Field | Example |
| --- | --- |
| Window title | `Downloads; *Setup*` |
| Process name | `notepad.exe; helper*.exe` |
| Class name | `CabinetWClass; Chrome_WidgetWin_?` |

Matching ignores case. `*` matches any number of characters and `?` matches one. A match in **any** field is enough to exclude a window; the fields are not combined into a single three-part condition. Without wildcards, title and class rules match their complete values.

These rules filter running windows. They do not remove pinned launchers or grant permission to show the Dock above fullscreen apps. Use fullscreen exclusions for that separate behavior.
