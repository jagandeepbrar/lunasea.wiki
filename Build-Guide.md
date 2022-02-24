> Will be expanded in the future for a more in-depth build guide

#### Requirements

1. Flutter Installed
2. [`derry`](https://pub.dev/packages/derry) Installed
3. [`flutterfire_cli`](https://pub.dev/packages/flutterfire_cli) Installed and [Configured](https://firebase.flutter.dev/docs/cli)
4. Prepare Keys & Certificates
    - [Developer Certificate (iOS/macOS only)](https://github.com/LunaSeaApp/LunaSea/wiki/Setup-of-Development-Certificate)
    - [Keystore (Android only)](https://github.com/LunaSeaApp/LunaSea/wiki/Configure-Keystore)

#### Developing

1. Clone the repository
    - `git clone git@github.com:CometTools/LunaSea.git`
2. Install the Flutter packages
    - `flutter pub get`
3. Prepare Generated Files
    - `derry generate localization`
    - `derry generate runner`
4. Start your simulator or plug in your device and ensure you have accepted it is a trusted device
5. Install LunaSea in development mode on your device or simulator
    - `flutter run`
