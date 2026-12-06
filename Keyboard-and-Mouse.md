## Activation and Settings

| Action | Shortcut or interaction |
| --- | --- |
| Show or hide the Dock | Ctrl+Alt+D by default |
| Search Settings | Ctrl+F while Settings is active |
| Open Settings when the Dock is already running | Launch `WinMac.Dock.exe` again |
| Open the Dock's menu | Right-click its background |
| Open an item's menu | Right-click the item, with default mouse actions |

Change or disable the activation shortcut in **General > Shortcut**. The shortcut editor accepts combinations using Ctrl, Alt, or Shift. If another application already uses your chosen combination, choose a different one.

The activation shortcut controls visibility. It does not override the permission that determines whether the Dock may appear above a fullscreen application.

## Default clicks

| Item | Left-click | Middle-click |
| --- | --- | --- |
| Closed application pin | Launch it | Depends on its configured item action |
| Running window | Activate or restore; an active window can minimize | Request a normal window close |
| Grouped application | Use the selected multi-window click behavior | Follow the configured close action for the item |
| File | Open with its associated application | Follow the relevant item behavior |
| Automatically pinned download or capture | Open the file | Can remove the automatic pin |

Individual or default mouse-button actions can change these behaviors. Inspect an item's menu and click settings when an item behaves differently from the defaults.

## Drag modifiers

| Situation | Behavior |
| --- | --- |
| Reorder an unlocked pin | Drag it along the Dock |
| Shift-to-remove enabled | Hold Shift while dragging an item outside the Dock |
| Icon positions locked | Hold Alt to drag an item out |
| Dragging from Explorer into an elevated Dock | Windows can block the drop because the applications have different permission levels |

Removing a pin by dragging does not delete its target. File operations performed through an application or Recycle Bin retain their ordinary meaning.

## Tray icon

With **Toggle dock visibility with a single click** enabled, single-click toggles visibility and double-click opens Settings. With it disabled, single-click opens Settings. Right-click opens the tray menu.

The tray icon can use Default, Monochrome, or Accent colour artwork. Keep it enabled if you want a convenient recovery route while experimenting with hide modes.

## Item menus and the Dock menu

**Show Dock settings in item context menus** adds access to Dock settings from item menus. The UI also describes the **Alt + right-click** gesture for showing Exit in the Dock menu when this option is enabled.

Menus are context-sensitive: running windows, folders, removable drives, modules, and supported system applications do not all expose the same commands.

## Scroll wheel actions

Under **Advanced > Mouse actions**, **Mouse scroll wheel action** offers None, Cycle app windows, Change app volume, Change global volume, Switch virtual desktop, and Change monitor brightness. The default is **Change app volume**. An action depends on the item or hardware supporting it.

When the Dock needs scrolling to reach its items, ordinary wheel input scrolls the Dock. **Use wheel action with Ctrl or Alt when Dock needs to be scrolled** lets you hold either modifier to invoke the selected action instead; this option is on by default.

**Show icons in menus**, under Advanced, controls glyphs in supported Dock menus.
