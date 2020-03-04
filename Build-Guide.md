This guide will help you build LunaSea from the source code with your own signing certificate.

### Step 0: Prerequisites

- A MacOS machine 
- Flutter installed
- Xcode installed
- An Apple ID
- Very basic Terminal knowledge
- A text editor (Built-in TextEdit should work fine, but I use VSCode)

### Step 1: Install Flutter Packages

1. In the root of the folder, run `flutter pub get` to install packages needed for LunaSea.

![Terminal Prompt](https://i.imgur.com/KtXqKSe.png)

### Step 1: Add Your Personal Signing Profile

Go into the `ios` folder, and open `Runner.xcworkspace` in Xcode (Ensure you do not open `Runner.xcodeproj` as it will not compile using this file).

1. Select "Runner" in the left-hand pane
2. Under "Targets", select "Runner"
3. Select "Signing & Capabilities"

![Xcode Picture](https://i.imgur.com/A3yPsEb.png)

4. Under "Signing", select the dropdown for the team (Should currently be `Unknown Name (<<My Team ID>>)`
5. Either add an account (your Apple ID) and select your name, or if already added then simply select your name

> If you are using a free developer account, it will have `(Personal Team)` beside your name

6. The status should show `Failed to register bundle identifier` because the bundle identifier needs to be unique for each profile

![Xcode Failure](https://i.imgur.com/FXV9eba.png)

7. Enter a **unique** bundle identifier (this does not need to resemble the current bundle identifier, it can be anything you want, but should follow the format of `<word>.<word>.<word>`, so for example I have used `app.lunasea.testprofile`
8. Once you enter a unique bundle identifier, hit "Try again" to fetch a new signing profile for this bundle identifier. You will see the `Apple Development: <Your email>` if you successfully created a signing profile

![Xcode Signing Profiles](https://i.imgur.com/GB2E5NV.png)

9. You can now close Xcode

### Step 2: Set Team Profile

1. Run `flutter build ios` in the root of the project
2. Wait for the following line: `Automatically signing iOS for device deployment using specified development team in Xcode project: <YOUR TEAM ID>`
3. Ctrl+C to cancel the operation, since you do not need to finish the build process at this point.

![Flutter build](https://i.imgur.com/ycNZP1R.png)

4. Copy your team ID, and go into the `ios` folder and make a copy of `ExportOptions.plist.sample`, naming it `ExportOptions.plist`
5. Open `ExportOptions.plist` and insert your team ID in the correct location (Marked with comments in the sample file)

![ExportOptions.plist](https://i.imgur.com/MlDQMoE.png)

6. Save the file (in the `ios` folder) and close your editor

### Step 3: Build the Project

1. In the root of the project, run `build_ipa`
 
> You may be prompted by your machine to allow access to the signing profile/certificate if you generated a brand-new one

2. Once completed, in the root of the project you should have an IPA file, `LunaSea.ipa`

![Build Output](https://i.imgur.com/xwL6vvd.png)

### Step 4: Installation

1. Plug in your device
2. Open Xcode
3. In the top menu bar, `Window` -> `Devices and Simulators`

![Device & Simulators](https://i.imgur.com/WJFpkFt.png)

4. Under the "Installed Apps" section of your device, hit `+`
5. Select the recently built .ipa file
6. Wait for installation to complete

![Device Installed](https://i.imgur.com/g7HL5ln.png)

### Step 5: On-Device Setup

This is a one time step, but the first time you attempt to run the application you will be prompted with an "Untrusted Developer" prompt telling you to accept the profile for this certificate.

1. Go into Settings on your device
2. Enter "General" -> "Profiles & Device Management"
3. Under "Developer App", select the profile that has your email (there will probably only be one)
4. Tap `Trust "Apple Developer: <<Your Email>>"`
5. And now LunaSea should be able to launch!

![iOS screenshots](https://i.imgur.com/NklKHZz.png)

### Notes

- If using a paid developer profile, the application will remain valid for **365 days**.
- If using a free developer profile, the application will remain valid for **7 days**.
- You will need to redo step 4 once a year or once a week (for paid and free accounts respectively).
- Reinstalling the application will not remove any user data, so your configuration will remain intact.

### Troubleshooting

##### Pod Install Failed?

Try executing the following in the root of the project:

```
flutter clean
rm -rf ios/Pods
rm -rf ios/.symlinks
rm -rf ios/Flutter/Flutter.framework
rm -rf ios/Flutter/App.framework
rm -rf ios/Flutter/Flutter.podspec
```