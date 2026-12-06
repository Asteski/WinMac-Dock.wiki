## Open Settings

Right-click the Dock background and choose **Dock settings**, use the tray icon menu, or launch `WinMac.Dock.exe` again. A second launch opens Settings or brings its existing window forward.

Press **Ctrl+F** in Settings to search. Selecting a result takes you to its control and expands the relevant group, and briefly highlights the setting. The navigation pane can collapse to icons when the window is narrow.

Most settings preview immediately. **Apply** saves the current changes and keeps Settings open. **OK** saves and closes. **Cancel** restores the last applied preferences. Settings explicitly described as startup or restart options take effect at that time.

## Set up the Dock

1. In **Positioning**, choose a display, screen edge, and alignment.
2. In **Appearance**, set your preferred icon size and background.
3. In **Visibility**, choose whether the Dock should remain visible or hide automatically.
4. Drag applications, shortcuts, files, or folders onto the Dock to pin them.
5. Open an item's **Properties** to configure its icon or item-specific options.
6. Enable **Run at startup** in **General** if you want the Dock to start at sign-in.

If dragging from Explorer does nothing, check whether the Dock is running as administrator. Windows restricts dragging from a normal Explorer window into an elevated application.

## First-launch behavior

These are fresh-install defaults for 1.1.0, not a promise that an existing configuration will be reset:

| Setting | Default |
| --- | --- |
| Position | Bottom, centered on the primary display |
| Preferred icon size | 40 px |
| Visibility | Always visible, with space reserved |
| Group windows | Off |
| Combine pinned icons with running applications | On |
| Activation shortcut | Ctrl+Alt+D, enabled |
| Run at startup | Off |
| Automatic update installation | Off; available for installed NSIS/MSIX copies |
| Mouse scroll wheel action | Change app volume |
| Ctrl/Alt wheel-action override when scrolling is needed | On |
| App attention animations | Enabled, Bounce |
| Show recent files / folders | Both on, five each |
| Animations | Windows default |
| Show Dock in Task View | Off |
| Allow Dock above all fullscreen applications | Off |
| Both immediate fullscreen hide options | On |

The initial pins are Start Menu, System Settings, Task Manager, File Explorer, Microsoft Store, Downloads, and Recycle Bin, separated into groups.

## Understand the item types

A **pin** stays in the Dock until you remove it. A **running-window item** follows an open window. An **automatic item**, such as a new download or connected drive, follows the relevant automatic-pinning settings.

Removing a pin removes the Dock entry, not its target file or application. Actions such as **Empty Recycle Bin** perform their normal Windows operation.

For the next step, see [Dock items](https://github.com/Asteski/WinMac-Dock/wiki/Dock-Items) or [Visibility and fullscreen](https://github.com/Asteski/WinMac-Dock/wiki/Visibility-and-Fullscreen).
