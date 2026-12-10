# SnapToZones

SnapToZones is a small Windows 10/11 tray app. While you drag a window, an overlay appears next to your cursor and shows every connected monitor with the layouts you chose for it. Drop the window on a zone and it snaps there.

**[Get SnapToZones from the Microsoft Store (free)](https://apps.microsoft.com/detail/9P8SSW540N96)**

> **Status:** early development. Things can change between releases. See the [latest release](https://github.com/ehakantas/SnapToZones/releases/latest).

## Contents

1. [Install](#install)
2. [Snap a window](#snap-a-window)
3. [Choose a theme](#choose-a-theme)
4. [Choose when the overlay appears](#choose-when-the-overlay-appears)
5. [Edit layouts](#edit-layouts)
6. [Change the overlay size](#change-the-overlay-size)
7. [Restore the previous size](#restore-the-previous-size)
8. [Start with Windows](#start-with-windows)
9. [Troubleshooting](#troubleshooting)
10. [Microsoft Store version](#microsoft-store-version)
11. [Uninstall](#uninstall)

## Install

There are two ways to get SnapToZones. Both are the same app.

**Microsoft Store (recommended):** open the [SnapToZones page in the Microsoft Store](https://apps.microsoft.com/detail/9P8SSW540N96) and choose **Get**. The Store keeps the app up to date for you.

**Installer:**

1. Open the [latest release](https://github.com/ehakantas/SnapToZones/releases/latest) and download `SnapToZones-Setup-<version>.exe`.
2. Run it. Setup installs for your user account only, so it does not ask for administrator rights.
3. Leave **Start SnapToZones when I sign in to Windows** ticked if you want the app to start automatically (it is ticked by default).
4. Finish setup. SnapToZones starts and puts an icon in the notification area (system tray).

The installer is updated by downloading a newer release; the Store version may be a little behind the latest release.

Right-click the tray icon, or double-click it to open Layouts. The menu looks like this:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/tray-menu-dark.png">
  <img alt="The SnapToZones tray menu with Layouts, Settings and Exit" src="docs/images/tray-menu-light.png">
</picture>

Requirements: 64-bit Windows 10 or 11. The installer ships everything the app needs, so you do not need to install .NET.

### About the SmartScreen warning (installer only)

The installer is not code-signed yet. Windows SmartScreen may show "Windows protected your PC" when you run it. If you trust the download, choose **More info**, then **Run anyway**. The Microsoft Store version does not show this warning.

## Snap a window

1. Start dragging any window by its title bar.
2. A panel appears next to the cursor, at the spot where the drag began. It shows a small picture of each monitor, and each monitor shows its layouts.
3. Move the cursor over a zone. The zone under the cursor is highlighted.
4. Release the mouse button. The window is resized and moved to fill that zone.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/snap-overlay-dark.png">
  <img alt="The snap panel while dragging a window, with one zone highlighted in blue" src="docs/images/snap-overlay-light.png" width="452">
</picture>

Good to know:

- The panel is placed once and then stays still, so you can carry the window into it. It never takes mouse clicks, so it does not get in the way.
- Zones fill the monitor's usable area, so the taskbar is never covered.
- A maximized window is restored first, then snapped.
- To make a window full screen on a monitor, release it on that monitor's name at the top of the panel (marked **Full screen**).
- If you release the mouse outside every zone, the window simply drops where you let go.
- Full-screen windows (games, video players) are ignored. No overlay appears and nothing snaps.
- Resizing a window by its edges or corners does not show the overlay. It only appears when you move a window.

## Choose a theme

SnapToZones comes in a light and a dark theme, and both the app window and the overlay panel follow it. By default it follows the Windows color mode. To change it, open **Settings...** and pick **Light**, **Dark** or **Use system setting** under **App theme**. It applies right away.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/settings-theme-dark.png">
  <img alt="The App theme setting with Light, Dark and Use system setting" src="docs/images/settings-theme-light.png">
</picture>

## Choose when the overlay appears

By default the overlay appears on every window drag. If that is too much, configure a key.

1. Right-click the tray icon and choose **Settings...**.
2. Under **Show the overlay while holding**, pick one of: **Nothing (always)**, **Shift**, **Ctrl**, **Alt**, or **Custom**.
3. For **Custom**, click the key box and press any keyboard key. Press **Esc** to cancel recording.

Settings are saved as soon as you change them. There is no Save button.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/settings-trigger-dark.png">
  <img alt="Settings page with the trigger key options" src="docs/images/settings-trigger-light.png">
</picture>

You can press the key before you start dragging or while you are already dragging. If you release the key before you drop the window, the overlay hides and the window is not snapped.

## Edit layouts

Open the editor from the tray icon: double-click it, or right-click and choose **Layouts...**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/layouts-editor-dark.png">
  <img alt="The layout editor with a three-zone layout and one zone selected" src="docs/images/layouts-editor-light.png">
</picture>

### Pick a monitor

Every connected monitor is listed on the left, with its resolution (**Monitor 1**, **Monitor 2 (main)**, ...). Select a monitor to see and edit the layouts the overlay shows for it. A monitor you have never configured shows the first layout. If you remove every layout from a monitor, the overlay stays off for it.

### Add, copy and remove layouts

- **New** adds a layout to this monitor. Start from **Blank (one zone)** or from one of four templates: Two columns, Three columns, Four quarters, Main plus two side.
- **Duplicate** pastes a copy of the selected layout into a monitor you choose, so you can reuse one layout on several monitors.
- **Delete** removes the selected layout from this monitor. If no other monitor uses it, it is deleted completely.
- **Move up** and **Move down** change the order. The overlay stacks a monitor's layouts from top to bottom in this order, and it shows at most the first four.
- Use the **Name** box to rename a layout.

### Shape the zones

- Click a zone to select it. The selected zone is shown with a blue outline.
- **Split top and bottom** and **Split side by side** cut the selected zone in two.
- **Remove zone** deletes the selected zone and gives its space to a neighbour. A layout always keeps at least one zone.
- Drag the blue bars between zones to resize neighbouring zones. A zone cannot get smaller than 5% of the screen.

Changes are saved automatically. The status line at the top right of the window confirms it.

## Change the overlay size

In **Settings...**, use the **Overlay size** slider (10% to 200%) or press **Reset** to go back to 100%. A preview below the slider shows the panel at its real size, with the zone under the cursor highlighted. It applies right away.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/settings-overlay-size-dark.png">
  <img alt="Overlay size slider with preview" src="docs/images/settings-overlay-size-light.png">
</picture>

## Restore the previous size

Grabbing a window that SnapToZones snapped by its title bar gives back the size it had before the snap. To turn this off, open **Settings...** and switch **Restore previous size** off. It is on by default.

## Start with Windows

In **Settings...**, switch **Start with Windows** on or off. This is the same per-user startup entry the installer creates.

## Troubleshooting

**Something is not working?** SnapToZones can write a diagnostic log to `%AppData%\SnapToZones\log.txt`. It is off by default. In **Settings...**, switch **Diagnostic log** on to record events such as drags and snaps. No window titles are written, and the file starts over at 1 MB.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/settings-logging-dark.png">
  <img alt="The Diagnostic log switch in Settings" src="docs/images/settings-logging-light.png">
</picture>

To report a problem, turn the log on, reproduce the problem, then open an [issue](https://github.com/ehakantas/SnapToZones/issues) and attach the relevant lines.

## Microsoft Store version

The Microsoft Store version is the same app, delivered through the Store. Differences from the installer build:

- The Store updates it. The app never updates itself.
- "Start with Windows" uses the Store package's startup entry. If you turned it off in **Settings > Apps > Startup**, Windows keeps it off until you turn it back on there.
- Windows keeps the settings and log inside the app's private data and removes them when you uninstall.

## Uninstall

Remove SnapToZones in **Settings > Apps > Installed apps**. For the installer version, your layouts and settings in `%AppData%\SnapToZones` are kept, so a later reinstall finds them again. Delete that folder if you want a clean slate. The Store version removes its data on uninstall.

## License

You may install and use SnapToZones free of charge on any computer you own or control, including computers provided by your employer or school, for personal or work use. You may not sell, redistribute, modify or reverse engineer it. See the [End User License Terms](EULA.md) for details.

The source code is not published. This repository holds the documentation, the privacy policy and the downloadable releases. Bug reports and feature requests are welcome as [issues](https://github.com/ehakantas/SnapToZones/issues).
