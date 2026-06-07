# UserPrivacyFinal

A small SwiftUI iOS app demonstrating how to request and respond to the user's
photo library privacy authorization using the Photos framework (`PHPhotoLibrary`).

The app shows the user's most recent photo and a count of their library, while
adapting its UI to every possible authorization state.

## Features

- Requests **read/write** photo library access with `PHPhotoLibrary.requestAuthorization`.
- Handles all authorization states with dedicated views:
  - **Not Determined** — prompts the user to allow access.
  - **Authorized / Limited** — displays the latest photo and total photo count;
    shows a note when access is limited to selected photos.
  - **Denied / Restricted** — explains the situation and offers a shortcut to
    the system Settings.
- Loads the most recent image via `PHAsset` / `PHImageManager`.

## Requirements

- Xcode 15 or later
- iOS 17 or later (uses `NavigationStack` and the `.task` modifier)

## Getting Started

1. Clone the repository:
   ```sh
   git clone git@github.com:Adithya-13/UserPrivacyFinal.git
   ```
2. Open `UserPrivacyFinal.xcodeproj` in Xcode.
3. Ensure an `NSPhotoLibraryUsageDescription` key is present in the target's
   Info settings (required for photo access prompts).
4. Build and run on a device or simulator.

## Project Structure

```
UserPrivacyFinal/
├── UserPrivacyFinalApp.swift   # App entry point
├── ContentView.swift           # Main view + authorization-state views
└── Assets.xcassets/            # App icons and colors
```

## License

No license specified.
