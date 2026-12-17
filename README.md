# Attendance

Attendance is a private, offline Android app for keeping your own work-attendance record.

The repository also contains a separate mobile-first web edition under [`web/`](web/). Android and web changes should be mirrored whenever the platform behavior makes sense, while keeping each implementation independent and easy to maintain.

## Included

- **Tardy & call-out tracking** for today or any earlier date
- Optional **exact late duration** (hours and minutes)
- **Hours worked** tracking with one editable entry per date
- **Last 30 days, chosen month, chosen year, and all-time** filters
- Decimal or H:MM clock-form entry for worked hours
- Current week, last week, current pay period, and last pay period hour totals
- Configurable pay-period dates and separate tardy/call-out counts
- Four-digit lunch entry that advances automatically from hour to minutes
- Optional clock-back-in lunch notification with a chime
- Dedicated Tardy and Call-Out history tabs opened from the summary counters
- Explicit Edit and Delete controls for correcting tardies and call-outs
- Native **PDF export and Android share sheet** for the active mode and filter
- Light and dark themes plus a default opening mode generated from every available main screen
- Full JSON backup/import for moving records between devices
- Optional Google Drive sync with visible create-file, link-file, sync, and disconnect controls
- Edge swipe or menu button to open the left-side navigation
- Larger launcher artwork, an app-logo shortcut to the selected default screen, and consistent circular navigation icons
- Private SQLite storage with no ads, analytics, or direct internet permission

## Web edition and self-hosting

The `web/` folder contains an installable progressive web app with the same attendance, hours, filters, settings, history, reports, and version 2 JSON backup format as Android. It stores records privately in the current browser. See [`web/README.md`](web/README.md) for the Docker Compose deployment and five-minute automatic GitHub update timer.

## Install the ready-made APK

1. Copy the latest `Attendance-v*.apk` to your Android phone.
2. Open it and allow installation from the app you used to open the file when Android asks.
3. Install **Attendance**.

The included APK is signed with a project-specific development certificate. Keep the same signing key for future builds if you want updates to install over this version without uninstalling it.

## Build the source

Open this folder in a current Android Studio release and run the `app` configuration, or use:

```bash
./gradlew assembleDebug
```

Requirements: JDK 17 and Android SDK 35. The project uses only Android platform APIs and has no third-party runtime dependencies.

## Data and exports

App records are stored in the app's private local database. Removing the app also removes those records unless you exported a backup or linked a Google Drive backup first. Drive sync uses Android's system file picker, so Attendance never receives your Google password or broad access to your Drive. PDF files are created in the app cache only when Export is tapped, then shared only to the destination selected in Android's share sheet.
