# Microsoft Store listing text (copy into Partner Center)

## Short description
Snap windows into your own zones on every monitor. Drag a window, drop it on a zone, done.

## Description
SnapToZones is a small tray app for Windows 10 and 11 that makes window management on multi-monitor setups fast.

While you drag a window, an overlay appears next to your cursor and shows every connected monitor with the layouts you chose for it. Drop the window on a zone and it snaps there. No shortcuts to memorize, and no need to move the mouse across screens.

- See all your monitors at once while dragging
- Choose a layout per drop: halves, thirds, quarters, grids and more
- Build and edit your own layouts with a visual editor
- Grab a snapped window and it returns to its former size
- Pick the trigger: always show, or hold a modifier key
- Resize the overlay to suit your screen and DPI
- Full-screen apps and games are left alone
- Optional start with Windows
- Lightweight, runs quietly in the notification area
- No account, no ads, no telemetry, no network access

SnapToZones is free for personal use. Downloads, guide and support: https://github.com/ehakantas/SnapToZones

## Features (one per line, max 200 chars each)
Overlay with all monitors appears while you drag a window
Drop a window on a zone to snap it
Custom layouts with a visual editor
Works across multiple monitors and mixed DPI
Window returns to its old size when you drag it out
Choose the trigger key and overlay size
Starts with Windows (optional)
No account, no ads, no data collection

## Search terms (keywords)
window snap, snap layouts, multi monitor, window manager, tiling, zones, fancy zones alternative, window layout

## Privacy policy URL
https://github.com/ehakantas/SnapToZones/blob/main/PRIVACY.md

## Website / support
https://github.com/ehakantas/SnapToZones (support: https://github.com/ehakantas/SnapToZones/issues)

## License terms
Leave the standard Microsoft license, or link to the PolyForm Noncommercial 1.0.0 text in LICENSE.

## Age rating (IARC questionnaire)
Utility / productivity app. Answer "No" to violence, sexual content, language, controlled substances, gambling, user-generated content sharing, online interaction, location sharing and purchases. Expected result: 3+ / Everyone.

## Notes for certification (runFullTrust)
The app is a classic desktop (.NET/WPF) program, so the package declares the restricted capability `runFullTrust`, which every packaged desktop app needs. Justification text:

> SnapToZones is a Win32/.NET desktop utility. It uses Win32 APIs (WinEvent hooks and SetWindowPos) to detect when the user drags a top-level window and to move or resize that window onto a zone the user picked. These APIs are not available to UWP apps, so the app must run as a full trust packaged desktop app. It collects no data and makes no network connections.

Test notes: "Run the app, it appears in the notification area. Drag any window by its title bar: an overlay with the monitor layouts appears; drop on a zone to snap. Right-click the tray icon for Layouts and Settings."

## Screenshots
Use the images in docs/images or the project's screenshots (at least one is required; 1366x768 or larger PNG is safest).
