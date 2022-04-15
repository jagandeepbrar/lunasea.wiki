> Will be expanded in the future for a more in-depth build guide

#### Requirements

1. Flutter Installed
2. Node.js Installed
3. Prepare Keys & Certificates
    - [Developer Certificate (iOS/macOS only)](https://github.com/LunaSeaApp/LunaSea/wiki/Setup-of-Development-Certificate)
    - [Keystore (Android only)](https://github.com/LunaSeaApp/LunaSea/wiki/Configure-Keystore)

#### Developing

1. Clone the repository
    - `git clone git@github.com:CometTools/LunaSea.git`
2. Install all packages
    - `npm install`
3. Prepare Generated Files
    - `npm run generate`
4. If you want to develop for iOS or Android, start your simulator or plug in your device and ensure you have accepted it is a trusted device
5. Install LunaSea in development mode on your device or simulator
    - `flutter run`

#### Next Steps

Want to develop Firebase features? You will need to register a Firebase account and create the API options file. Install [`flutterfire_cli`](https://pub.dev/packages/flutterfire_cli) and [configure it](https://firebase.flutter.dev/docs/cli).