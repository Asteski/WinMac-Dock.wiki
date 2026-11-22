# Placement and displays

## Choose a screen edge

In **Positioning**, choose Top, Left, Bottom, or Right. Horizontal docks align Left, Center, or Right; vertical docks align Top, Center, or Bottom.

**Display** selects one monitor or **All Monitors**. With multiple displays, Settings identifies the display whose placement you are editing.

| Saved per display | Shared across the Dock |
| --- | --- |
| Edge and alignment | Theme and background |
| Dock visibility mode | Preferred icon size and spacing |
| Magnification enabled/disabled | Items and most behavior preferences |

Read the display-scope notes in Settings when editing a multi-monitor layout. Changing a shared preference affects the other Dock instances too.

## Spacing and margins

| Control | Range | Purpose |
| --- | --- | --- |
| Space between icons | -16 to 8 px | Tighten or separate adjacent icons |
| Gap from screen edge | -12 to 12 px | Adjust the gap relative to the screen edge |
| Inner Dock margins | 0 to 8 physical pixels | Adjust the Dock's outer layout margins |

Margins can be linked or adjusted individually. Negative icon spacing tightens adjacent icons; space beside separators does not continue shrinking below its zero-spacing size.

**Gap from screen edge** and **Activate dock through screen-edge gap** are under **Effects > Screen-edge gap**. Activating through a positive gap lets the area between the Dock and screen edge participate in Dock interaction.

## Spanning and crowded docks

**Span the full screen edge**, under Effects, expands the Dock along its screen edge. You can make spanning conditional on maximized windows or full edge coverage and make corners square while spanning.

If items no longer fit, the Dock reduces the displayed icon size within its fitting limits. It uses scrolling when needed. The preferred size returns when enough space is available. Expanded spacers use spare space rather than forcing every icon to remain enlarged or compressed.

## Reserved space

**Reserve space for the dock** is available for **Always visible** and **Hide for maximized applications**. It asks Windows to keep ordinary windows out of the Dock's area.

Delay, overlap, and screen-edge-toggle modes use an overlay without reserved space. In maximized-app mode, a reservation can remain while the Dock is hidden if reservation is enabled.

Manual reveal can temporarily overlay the workspace or restore its reservation. See [Visibility and fullscreen](https://github.com/Asteski/WinMac-Dock/wiki/Visibility-and-Fullscreen).

## Windows taskbar interaction

If the Dock and Windows taskbar share a screen edge, **Toggle at screen edge** is unavailable. Use another hide mode, move the Dock, or use its activation shortcut and tray commands.

**Hide Windows taskbar** saves its placement and auto-hide state, moves it to the bottom if needed, enables auto-hide, and hides it. Turning the option off or exiting the Dock restores the saved state. Recovery information is kept for interrupted exits.
