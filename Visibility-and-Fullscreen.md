# Visibility and fullscreen applications

## Choose a visibility mode

Set **Dock visibility** under Visibility. The mode is saved per display.

| Mode | Normal desktop behavior |
| --- | --- |
| Always visible | Keep the Dock visible, subject to fullscreen, manual hiding, and other visibility rules |
| Hide after delay | Hide when you stop interacting with it |
| Hide for maximized applications | Hide for maximized application windows on the Dock's display |
| Hide when active window overlaps | Hide when the active window overlaps the Dock |
| Toggle at screen edge | Use a screen-edge gesture to switch visibility |

Fullscreen behavior is controlled separately. **Always visible** does not override fullscreen hiding.

## Delays and manual reveal

| Setting | Applies to | Range |
| --- | --- | --- |
| Automatic hide delay | Ordinary automatic hiding after interaction ends | 0-5000 ms |
| Edge reveal delay | Waiting at the configured screen-edge trigger | 0-2000 ms |
| Temporary overlay hide delay | Hiding a temporary reveal while the Dock remains manually hidden | 0-5000 ms |
| Dock animation | Animated hide/reveal transition duration | 0-1000 ms |

The fresh-install hide delays are 500 ms for automatic hiding, 500 ms for temporary overlays, and 150 ms for edge reveal. Duration and delay are separate: the delay determines when a transition starts, and animation controls the transition itself.

**Mouse reveal behaviour** controls a manually hidden Dock: Temporary overlay, Restore dock reservation, or Disabled. Toggle-at-edge mode has its own gesture behavior. **Use the entire screen edge to reveal or hide the dock** widens the pointer trigger beyond the Dock's length.

## Fullscreen options

Open **Exclusions > Fullscreen**.

| Setting | Default | Behavior |
| --- | --- | --- |
| Hide immediately for fullscreen applications | On | Hide without delay or animation for fullscreen applications that are not allowed to reveal the Dock above them |
| Allow dock above fullscreen applications | Off | Allow reveal above all fullscreen applications |
| Hide immediately when an allowed fullscreen app becomes active | On | Hide immediately on activation of an allowed fullscreen app, while retaining later reveal |
| Fullscreen exclusions | Empty | Allow reveal for matching apps and keep their normal background updates |

To allow the Dock above one application, add that app to **Fullscreen exclusions**. To allow it above every fullscreen application, enable the global **Allow dock above fullscreen applications** option.

An allowed app does not keep the Dock permanently visible. After the initial fullscreen hide, reveal it with the activation shortcut or the configured screen edge. Keep the pointer over the Dock while using it; when interaction ends, the usual hide delays apply. The separate temporary-overlay delay still applies if it remains manually hidden.

## Add an exclusion

1. Open **Fullscreen exclusions**.
2. Select a running application and choose **Add selected application**, or enter a manual identity and choose **Add**.
3. Save the dialog, then apply the Settings changes.

| Manual entry | Matches |
| --- | --- |
| `vlc.exe` | That executable name in any installation folder |
| `C:\Apps\Player\player.exe` | That full executable path |
| A registered app ID | That specific application identity |

Fullscreen entries are case-insensitive identity matches. They are **not** the wildcard rules used by the separate process exclusion list. Add entries individually in the fullscreen dialog.

## Background activity

The Dock automatically reduces background refresh and animation work while it is hidden behind a fullscreen application. It does not try to classify that application as a game, and it does not change Windows Game Mode.

Revealing the Dock or leaving fullscreen resumes work and reconciles deferred file and drive changes. Fullscreen-excluded apps retain normal background updates. The global permission to reveal above fullscreen apps does not, by itself, exempt those apps from background reduction.

For windows missing from the Dock altogether, see the process rules in [Windows and thumbnails](https://github.com/Asteski/WinMac-Dock/wiki/Windows-and-Thumbnails).
