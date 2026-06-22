# FT - Furniture App (Flutter)

## Quick description

A Flutter-based furniture marketplace app (consumer and seller flows) that lets users browse items, place orders, and manage listings. This repository contains the app source code, platform folders (Android, iOS, web, desktop), assets, and backend API scripts in the `API's/` folder.

## Features

- Buyer and seller interfaces
- Authentication and session management
- Browse, search, and view item details
- Create and manage product listings (seller)
- Place orders and view order history
- Reviews and notifications
- Cross-platform: Android, iOS, web, and desktop targets supported

## Requirements (quick)

- Flutter SDK (stable channel). Install from https://flutter.dev
- Android SDK / Xcode for mobile builds (as applicable)
- A connected device or emulator for `flutter run`
- Recommended: Dart >=2.17 and matching Flutter stable release

## Quick setup (in short steps)

1. Install Flutter and platform tooling (Android Studio/Xcode) following Flutter docs.
2. From the project root, fetch packages:

```bash
flutter pub get
```

3. Ensure a device/emulator is available or target a platform (web: `-d chrome`).

## How to run it

- Run on connected device/emulator:

```bash
flutter run
```

- Run on a specific device (example Android):

```bash
flutter run -d emulator-5554
```

- Build release for Android:

```bash
flutter build apk --release
```

- Build for web:

```bash
flutter build web
```

If you need to run platform-specific setup (Android keystore, iOS signing), follow the Flutter platform docs for signing and deployment.

## Quick FAQ's

- Q: Where is the API code?
	- A: Backend PHP scripts are in the `API's/FurnitureProjectAPI/` folder.
- Q: Which Flutter channel should I use?
	- A: Use the stable channel unless you need a specific feature from beta/dev.
- Q: How do I reset sample data?
	- A: Check `lib/models/sample_data.sql` and `lib/models/Furniture_Touch.sql` for SQL fixtures used by the backend.
- Q: Who do I contact for permission to use or redistribute?
	- A: See the License section below.

## License (use only with author's permission)

All rights reserved. This repository and its contents are not available for reuse, redistribution, or commercial use without explicit permission from the repository owner. To request permission, open an issue or contact the repository owner directly.

---

If you'd like, I can: 1) adjust wording or add badges/screenshots, 2) commit the `README.md` to a new branch, or 3) add a `CONTRIBUTING.md` and `LICENSE` file with a permissive or custom license text—tell me which you'd prefer.
