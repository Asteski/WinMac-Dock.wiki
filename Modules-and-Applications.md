**Settings > Dock items** separates Modules, Folders, and Applications. Supported system components have dedicated settings, and Applications separates **Installed apps** from **System components**.

## Start menu, Search, and Task View

These modules invoke native Windows actions. They do not require simulated Windows-key shortcuts.

| Module | Artwork options |
| --- | --- |
| Start menu | Rounded or square, monochrome or colorful presets, plus custom light/dark icons |
| Search | Default or Modern Search, plus custom artwork |
| Task View | Default Windows artwork or custom light/dark icons |

Module animation controls are independent. Modern Search uses the native sparkle animation where the Windows version provides it. Choosing a custom icon or disabling a module's animation changes its artwork behavior, not the Windows feature it opens.

Opening Task View from the Dock does not require Windhawk. Keeping the Dock visible **inside** Task View requires the optional bridge described below.

## Task View Bridge

1. Install Windhawk separately.
2. Add the **WinMac Dock Task View Bridge** mod using the source included in the release's `integrations` folder.
3. Enable the mod in Windhawk.
4. Enable **Show dock in Task View** under **Visibility > Desktop & Task View**.
5. Check the bridge status shown beneath that setting.

The source copy in the repository is [winmac-dock-task-view.wh.cpp](https://github.com/Asteski/WinMac-Dock/blob/main/mods/winmac-dock-task-view.wh.cpp). You can also use the source supplied with the release package.

The visibility option is off by default. The Dock runs without the bridge; only Task View integration depends on it.

## Recycle Bin

Recycle Bin has empty and full artwork, optional separate dark-mode icons, an emptying confirmation option, and sound settings.

Choose separate sound files for **moving items to the bin** and **emptying it**, preview playback, and set their volumes up to **200%**. Larger values amplify playback and may sound distorted with an already loud source. **Play sounds** controls the configured playback.

Opening Recycle Bin and emptying it are distinct actions. Removing its Dock pin does not empty it.

## Application-specific menus

Supported command groups can be placed in the **Main menu**, in a **Submenu**, or **Hidden**. Available commands depend on the application and its installed configuration.

| Application | Configurable groups or integration |
| --- | --- |
| File Explorer | Recent files and folders, pinned locations, connected-drive pinning, and an existing-window new-tab action where supported |
| Microsoft Edge | Favorites, Workspaces, and Profiles |
| Xbox | Categories and Games; game discovery also includes supported Steam, EA, and Battle.net installations |
| Windows Terminal | Profiles |
| Snipping Tool | Tasks, saved-capture folders, and automatic screenshot/recording pins |
| Windows Settings and Microsoft Store | Additional commands |

These integrations do not install the associated applications or games. A missing favorite, profile, or game can reflect that app's local configuration or an unavailable installation.

The **Run as administrator** option is available for supported launch targets. An elevated Dock can also expose **Run as a user** for supported application launches. See [Keyboard and mouse](https://github.com/Asteski/WinMac-Dock/wiki/Keyboard-and-Mouse) for normal click behavior.

## File Explorer recent items

**Show recent files** and **Show recent folders** are independent options. Both are enabled by default, with maximums of **5 files** and **5 folders**. Existing saved choices are retained when upgrading.
