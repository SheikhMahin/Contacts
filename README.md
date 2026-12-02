# Contacts — Flutter Contact List UI

A cross-platform **Flutter** user-interface application implementing a clean Material Design contact list screen with structured input fields and scrollable contact cards.

---

## 1. Project Overview & Problem Solved

**Contacts** provides a lightweight mobile UI layout for capturing contact names and phone numbers alongside a scrollable list of contact cards. It serves as a foundational Flutter widget composition and layout exercise using Material components (`Scaffold`, `AppBar`, `TextFormField`, `ElevatedButton`, `ListView.builder`, `Card`, `ListTile`).

---

## 2. Verified Features

Based strictly on `lib/main.dart` and `pubspec.yaml`:

- **Root Material Application (`ContactApp`):** Configures a `blueGrey` Material theme (`ThemeData`) and launches `ContactListScreen`.
- **Contact Input Section:** Two outlined `TextFormField` inputs managed by `TextEditingController`s (`_nameController`, `_phoneController`) and a full-width `ElevatedButton` (`Add`).
  - *Note on current implementation:* The `Add` button callback (`onPressed: () {}`) is currently a UI stub and does not append new entries or persist state.
- **Scrollable Contact Cards (`ListView.builder`):** Renders an in-memory `_contacts` list inside styled `Card` + `ListTile` items featuring person avatars, highlighted contact names, phone subtitles, and trailing phone icons.
- **Multi-Platform Flutter Scaffolding:** Includes generated runner directories for `android`, `ios`, `web`, `windows`, `linux`, and `macos`.

---

## 3. Technology Stack

| Component | Details |
| :--- | :--- |
| **Framework** | Flutter (Material Design) |
| **Language** | Dart (SDK `^3.10.8`) |
| **Dependencies** | `flutter`, `cupertino_icons: ^1.0.8` |
| **Dev Dependencies** | `flutter_test`, `flutter_lints: ^6.0.0` |

---

## 4. Architecture & Directory Structure

```text
Contacts/
├── lib/
│   └── main.dart          # ContactApp & ContactListScreen (form UI + ListView.builder)
├── test/                  # Flutter test directory
├── android/               # Android runner
├── ios/                   # iOS runner
├── web/                   # Web runner
├── windows/               # Windows desktop runner
├── linux/                 # Linux desktop runner
├── macos/                 # macOS desktop runner
├── pubspec.yaml           # Package manifest & dependencies
├── analysis_options.yaml  # Dart/Flutter lint configuration
└── README.md
```

---

## 5. Prerequisites & Installation

- **Flutter SDK** (bundled with Dart `^3.10.8`): [docs.flutter.dev/get-started/install](https://docs.flutter.dev/get-started/install)

```bash
git clone https://github.com/SheikhMahin/Contacts.git
cd Contacts
flutter pub get
```

---

## 6. Configuration & Environment Setup

No environment variables, API keys, or backend services are required.

---

## 7. Running the Project

```bash
# Run on a connected device, emulator, or desktop/web target
flutter run

# Run static analysis / widget tests
flutter analyze
flutter test
```

---

## 8. Visual Previews

Screenshots have not yet been added to this repository.

---

## 9. Roadmap / Planned Enhancements

*The items below are planned improvements and are **not** currently implemented:*

- Wire the `Add` button to validate non-empty name/phone inputs and append items via `setState()`.
- Support editing, deleting, and searching contacts.
- Add local persistence (`shared_preferences` or SQLite/Hive) and dispose `TextEditingController`s cleanly.

---

## 10. License

No license file is currently included in this repository.
