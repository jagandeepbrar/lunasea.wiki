> Will be expanded in the future for a more in-depth build guide

#### Requirements

1. Flutter Beta Installed
2. [`derry`](https://pub.dev/packages/derry) Installed
2. Prepare Keys & Certificates
    - [Developer Certificate (iOS/macOS only)](https://github.com/LunaSeaApp/LunaSea/wiki/Setup-of-Development-Certificate)
    - [Keystore Configured (Android only)](https://github.com/LunaSeaApp/LunaSea/wiki/Configure-Keystore)
3. [FlutterFire Configured](https://firebase.flutter.dev/docs/manual-installation#platform-setup) 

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
