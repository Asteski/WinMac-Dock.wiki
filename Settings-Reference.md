Use **Ctrl+F** in Settings to find a label. The navigation pane can collapse at narrower window widths. Most changes preview immediately; Apply saves them, OK saves and closes, and Cancel restores the last applied preferences.

Defaults below refer to a fresh 1.1.0 configuration. Existing saved values are retained. A control's enabled state can depend on another option.

## Categories

| Category | Scope | Detailed guide |
| --- | --- | --- |
| General | Updates, tray, startup, shortcut, and permissions | [Configuration and commands](https://github.com/Asteski/WinMac-Dock/wiki/Configuration-and-Commands) |
| Appearance | Theme, icons, Dock surface, indicators, thumbnails | [Appearance and effects](https://github.com/Asteski/WinMac-Dock/wiki/Appearance-and-Effects) |
| Positioning | Monitor, edge, alignment, spacing, margins | [Placement and displays](https://github.com/Asteski/WinMac-Dock/wiki/Placement-and-Displays) |
| Visibility | Hide mode, mouse reveal, workspace and window behavior | [Visibility and fullscreen](https://github.com/Asteski/WinMac-Dock/wiki/Visibility-and-Fullscreen) |
| Effects | Startup, gap, spanning, separators, attention, taskbar | [Appearance and effects](https://github.com/Asteski/WinMac-Dock/wiki/Appearance-and-Effects) |
| Dock items | Modules, folders, applications | [Dock items](https://github.com/Asteski/WinMac-Dock/wiki/Dock-Items) |
| Exclusions | Process rules and fullscreen exceptions | [Windows and thumbnails](https://github.com/Asteski/WinMac-Dock/wiki/Windows-and-Thumbnails) |
| Advanced | Motion, item interaction, automatic group order | [Keyboard and mouse](https://github.com/Asteski/WinMac-Dock/wiki/Keyboard-and-Mouse) |

## General

| Control | Meaning |
| --- | --- |
| Installed version / Check for updates | Check the project's published release information; automatic installation is controlled separately |
| Download and install updates automatically | Off by default; installed NSIS/MSIX copies only; save with Apply or OK |
| Dock display language | Experimental 22-language selection; apply and restart |
| View release notes / Open configuration folder | Open release information or the per-user settings folder |
| Show tray icon / Tray icon style | Show a tray entry and choose Default, Monochrome, or Accent colour |
| Toggle dock visibility with a single click | Change the tray's single-click behavior; double-click opens Settings in toggle mode |
| Run at startup | Register or remove the current user's sign-in task; off by default |
| Use a keyboard shortcut to show or hide the dock | Enable the configurable activation shortcut; Ctrl+Alt+D by default |
| Always run as administrator | Use elevation after restarting the Dock |
| Restart WinMac Dock as administrator | Restart elevated for this session |

## Appearance

| Control group | Choices and behavior |
| --- | --- |
| Appearance | Windows default, Light, or Dark |
| Dock background effect | Default, None, Acrylic, or Mica; available material sliders vary by effect |
| Background tint | Default, Windows accent, or a custom color with adjustable strength |
| Dock corners and border | Rounded corners, border visibility, color, and opacity |
| Preferred dock icon size | 16, 20, 24, 28, 32, 40, 48, 56, or 64 px |
| Custom folder flyout icon size | Enable a separate size instead of inheriting Dock size |
| Show icon labels / Show file extensions | Control names and extension display in labels and folder flyouts |
| Show icon highlights / Icon highlight style | Background, Border, or Background + border |
| Running and grouped indicators | Independent visibility controls |
| Item indicator shape, position, opacity, colour | Style and locate running-item indicators |
| Item indicator accent colour | Off, Focused application, or All running applications |
| Pill-shaped indicator size | Small, Medium, or Large focused-pill length |
| Group indicator shape and position | Circle or Squircle; one of four corners |
| Keep indicators at icon base | Anchor their position to the icon base |
| Square indicators with square corners | Adapt eligible indicator corners when the Dock is square |
| Show indicators for auto-pinned items | Independently show automatic-item indicators |
| Automatic item indicator shape | Default, Match item indicators, Pill, or Circle |
| Show window thumbnails | Use captured artwork for eligible separate windows |
| Window thumbnail corners | Dynamic, Rounded, or Squared; requires thumbnails |
| Show app badges on window thumbnails | Requires thumbnails |
| Use Explorer location icons on window thumbnails | Requires thumbnails and application badges |

## Positioning

| Control | Choices or range |
| --- | --- |
| Display | A connected display or All Monitors |
| Dock position | Top, Left, Bottom, or Right; per display |
| Dock alignment | Start, center, or end along the chosen edge; per display |
| Space between icons | -16 to 8 px |
| Inner margins | 0-8 physical pixels, linked or separate |

Gap controls are under **Effects > Screen-edge gap**. Edge, alignment, visibility mode, and magnification enabled/disabled are saved per display; most other preferences are shared.

## Visibility

| Control | Behavior or dependency |
| --- | --- |
| Dock visibility | Always visible, Hide after delay, Hide for maximized applications, Hide when active window overlaps, or Toggle at screen edge |
| Start dock hidden | Unavailable with Always visible; takes effect on startup |
| Reserve space for the dock | Available with Always visible or Hide for maximized applications |
| Show dock when an app needs attention | Hold the Dock visible for an attention request where other visibility rules permit |
| Mouse reveal behaviour | Temporary overlay, Restore dock reservation, or Disabled for manually hidden Dock reveals |
| Temporary overlay hide delay | 0-5000 ms |
| Use the entire screen edge to reveal or hide the dock | Expand the edge trigger along the screen |
| Edge reveal delay | 0-2000 ms |
| Minimize to dock | Use the matching Dock item as Windows' minimize/restore destination |
| Show minimized applications only | Requires Minimize to dock; pinned launchers remain visible |
| Keep dock visible when peeking at the desktop | Control desktop Peek visibility |
| Show items from all virtual desktops | Include eligible running windows across desktops |
| Show dock in Task View | Off by default; requires the Windhawk bridge |

Window grouping, combination, and multi-window click behavior are covered in [Windows and thumbnails](https://github.com/Asteski/WinMac-Dock/wiki/Windows-and-Thumbnails). Use Settings search to find their controls.

## Effects

| Control | Behavior |
| --- | --- |
| Animations | Windows default (default), Enabled, or Disabled |
| Animate dock on startup | Slide in when startup begins visible; on by default |
| Gap from screen edge | -12 to 12 px |
| Activate dock through screen-edge gap | Extend Dock interaction through a positive gap |
| Span the full screen edge | Expand along the screen edge |
| Span only for maximized windows or full edge coverage | Make spanning conditional |
| Disable rounded corners while spanning | Use square corners while spanning |
| Disable app attention animations / App attention animation | Disable attention effects or choose Bounce/Blink/Pulse; enabled with Bounce by default |
| Animate folder flyout closing | Optional Grid/List closing animation; off by default |

## Exclusions

| Control | Behavior |
| --- | --- |
| Process exclusion list: Window title, Process name, Class name | Semicolon-separated rules; `*` and `?` wildcards; any matching field excludes a running window |
| Hide immediately for fullscreen applications | On by default |
| Allow dock above fullscreen applications | Off by default |
| Hide immediately when an allowed fullscreen app becomes active | On by default; later reveal remains available |
| Fullscreen exclusions | Individual executable names, paths, or app IDs; no wildcard matching |

Read [Visibility and fullscreen](https://github.com/Asteski/WinMac-Dock/wiki/Visibility-and-Fullscreen) before combining these options. Process exclusion and fullscreen exclusion lists serve different purposes.

## Advanced

| Control | Choices or range |
| --- | --- |
| Dock and flyout shadows | Independently controlled; both on by default |
| Hide leading automatic separator | Hide the divider before the first automatic group |
| Hide Windows taskbar | Save, adjust, hide, and later restore the Windows taskbar |
| Enable magnification | Per display; unavailable when animations are disabled |
| Hover magnification | 0-100% |
| Magnification span | 1-9, using the available slider steps |
| Magnification transition | 0-1000 ms |
| Dock animation | 0-1000 ms |
| Click animation duration | 50-2000 ms |
| Launch and attention bounce duration | 100-2000 ms |
| Automatic hide delay | 0-5000 ms |
| Hold Shift to drag items outside the dock | Require Shift for normal drag-out removal; Alt is used when positions are locked |
| Items order | Order automatic groups, running windows, and Recycle Bin after pinned items |
| Mouse scroll wheel action | None, Cycle app windows, Change app volume (default), Change global volume, Switch virtual desktop, Change monitor brightness |
| Use wheel action with Ctrl or Alt when Dock needs to be scrolled | On by default; under Mouse actions |
| Use Explorer's delete confirmation dialogue | Under Items; follows Windows and does not enable confirmations disabled there |
| Show icons in menus | Show glyphs in supported Dock menus |
| Show Dock settings in item context menus | Include Settings access in item menus; see the related Alt + right-click description |

## Dock items

Modules, Folders, and Applications expose options relevant to each item rather than every global setting. Folder layouts, light/dark icons, Recycle Bin sounds, download and capture pinning, and application-specific command groups are documented in [Folders and automatic items](https://github.com/Asteski/WinMac-Dock/wiki/Folders-and-Automatic-Items) and [Modules and applications](https://github.com/Asteski/WinMac-Dock/wiki/Modules-and-Applications).

File Explorer's **Show recent files** and **Show recent folders** default to on, with maximums of five each. Newly pinned files use thumbnails by default; file Properties calls this **Show as a thumbnail**. Application, folder, and module preferences can survive repinning, but file display preferences are not restored after unpinning.
