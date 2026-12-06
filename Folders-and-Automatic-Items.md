## Folder views

Pin a folder, open its Properties, and choose **Show content as**. Folder settings are also available through **Dock items > Folders**.

| View | Use it for |
| --- | --- |
| Fan | A fan-shaped arrangement of folder contents |
| Grid | A visual collection of icons or thumbnails |
| List | Compact names and icons |
| Menu | A native menu-style folder listing |

Sort by **Name**, **Size**, **Date modified**, **Date created**, or **Type**, and set the order. Grid rows and columns range from **1 to 7**. **Show files only** filters out subfolders. **Hide folder name header** applies to Grid and List, not Menu.

**Display as** changes the Dock item itself: **Folder** uses its folder artwork; **Stack** previews its contents. This is separate from the view that opens when clicked. Downloads can optionally show its Downloads icon beneath the stack.

Flyout icon size follows the Dock by default. Enable **Custom folder flyout icon size** in Appearance to use a separate size. List height adapts to its content rather than always filling the Grid's height.

## Downloads

Configure Downloads through **Dock items > Modules** or its Properties.

| Control | Behavior |
| --- | --- |
| Pin newly downloaded files | Add recent downloads as individual Dock items |
| Limit pins to | Keep between 1 and 9 recent download pins |
| Open files automatically after downloading | Open new downloads with their associated application |
| Unpin after opening | Remove an automatic download pin after opening it from the Dock |

Automatic opening is off by default. Download pinning and unpin-after-opening are enabled in the fresh-install defaults. An unpinned download remains in its folder.

Downloads also offers **Display files from bottom to top**. Use its menu to clear automatic download pins without deleting the underlying files.

## Screenshots and recordings

Open Snipping Tool's Dock settings or Properties and enable **Pin new screenshots and screen recordings**. Set a maximum capture pin count from **1 to 9**, and choose whether to unpin after opening.

The screenshots and screen-recordings folder controls use Snipping Tool's save locations. Changing them also changes Snipping Tool's locations; they are not independent Dock-only watch folders. If those settings cannot be read or changed, the dialog reports the error.

Capture pinning follows files saved to those folders. A capture copied only to the clipboard does not create a file to pin.

## Connected drives

File Explorer's Dock Properties can **Automatically pin connected USB drives and memory cards**. Automatically added drive items are removed when disconnected. Manually pinned drive items are kept.

A drive's folder view can use Fan, Grid, List, or Menu. Disk items use **Open disk** rather than **Open folder**. Use the available eject command for removable media before physically disconnecting it.

## Items order

Use **Items order** in Advanced to arrange external drives, downloads, screenshots, recordings, unpinned windows, and Recycle Bin after pinned items. This controls the automatic groups' order; it does not rearrange every individual manual pin.

If an automatic item seems missing, check its pin limit, unpin-after-opening option, the source folder or drive connection, and [fullscreen background behavior](https://github.com/Asteski/WinMac-Dock/wiki/Visibility-and-Fullscreen).

## Copying and deleting files

Automatically pinned screenshots offer **Copy image** below **Copy**. For manually pinned images or text files, use **Copy image** or **Copy file content** in **Options**. Video files retain ordinary file copying; copying video content is not supported.

**Use Explorer's delete confirmation dialogue**, under **Advanced > Items**, follows Explorer's confirmation preference when deleting files from folder views. Enabling it in the Dock does not restore prompts disabled in Windows. Recycle Bin's emptying confirmation is a separate option.
