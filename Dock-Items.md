## Pin and arrange items

Drag an application, shortcut, file, or folder from Explorer onto the Dock, or use **Add new item** in the Dock's context menu. Drag pinned items along the Dock to change their order.

**Lock icon positions** prevents normal rearranging and pinning by dropping. The **Hold Shift to drag items outside the dock** option is under **Advanced**. With it enabled, hold Shift while dragging an item out to remove it. When positions are locked, hold Alt to drag an item out.

Removing a pin does not delete the target. You can also remove it from its context menu without dragging.

## Create a shortcut

Use **Add new item > New shortcut** for a command, executable, URL, or Windows URI handler. Supply a target and, where needed, arguments and a working directory. The shortcut can have a custom name and icon.

| Example | Target | Arguments |
| --- | --- | --- |
| Open Notepad | `notepad.exe` | Leave blank |
| Open a website | `https://github.com/Asteski/WinMac-Dock` | Leave blank |
| Open Windows Settings | `ms-settings:` | Leave blank |
| Run a PowerShell script | `pwsh.exe` | `-File "C:\Scripts\Example.ps1"` |

Keep executable arguments in their separate field. Use a full executable path when a short name is not available through Windows' search paths. Required applications and URI handlers must be installed.

## Properties and saved preferences

Right-click an item and open **Properties**. Ordinary shortcuts expose target, arguments, working directory, and application identity fields. Built-in modules and recognized system applications show a simplified set of relevant options.

An application identity identifies a registered app; it is not a window title. Retain it for packaged apps or browser-installed apps so their pins reopen the correct application.

**Settings > Dock items** offers separate pages for Modules, Folders, and Applications. Modules and supported system components can have saved preferences even while unpinned. Application, folder, and module preferences are remembered when you unpin and re-pin them. File preferences are not restored on repinning: newly pinned files use thumbnails by default. Change **Show as a thumbnail** in file Properties to choose the display for the current pin.

## Icons

Choose a default/light icon and an optional dark icon. Link the icons to use the same artwork in both themes. Supported choices include image files, SVG artwork, and embedded icons from EXE or DLL files. Browsing an EXE or DLL can open the embedded-icon chooser.

Custom icon files must remain accessible. If a target disappears, correct its path in Properties or re-pin it from its new location. See [Troubleshooting](https://github.com/Asteski/WinMac-Dock/wiki/Troubleshooting) for missing artwork.

## Spacers and separators

| Item | Purpose | Behavior |
| --- | --- | --- |
| Spacer | An empty icon-sized slot | Can be dragged, removed, or added beside another spacer |
| Expanded spacer | Flexible empty space | Fills available Dock length and shrinks as items are added |
| Separator | A visual divider | Uses a valid interior gap between items |

Use a spacer's context menu to expand it or add another beside it. Directions adapt to horizontal or vertical Dock placement.

Separators cannot stack or occupy either end of the Dock. If removing an end pin leaves a separator at the edge, that separator is removed too. Automatic item groups have their own divider behavior; **Hide leading automatic separator** controls the divider before the first automatic group.

## Copy file content or images

For manually pinned supported images and text files, open the item's **Options** submenu:

- **Copy image** copies image content for pasting into an app that accepts images.
- **Copy file content** copies text from formats such as TXT, Markdown, JSON, and common source-code files.

The ordinary **Copy** command still copies the file itself. Video-content copying is not supported. Automatically pinned screenshots expose **Copy image** directly below **Copy**. Content copying is limited to supported files up to 32 MB.
