> A more fleshed-out build guide with images will be added soon!

### Step 0: Prerequisites

- A MacOS machine 
- Flutter installed
- Xcode installed
- An Apple ID

### Step 1: Install Flutter Packages

1. In the root of the folder, run `flutter pub get` to install packages needed for LunaSea.

![Terminal Prompt](https://i.imgur.com/KtXqKSe.png)

### Step 1: Add Your Personal Signing Profile

Go into the `ios` folder, and open `Runner.xcworkspace` in Xcode (Ensure you do not open `Runner.xcodeproj` as it will not compile using this file).

1. Select "Runner" in the left-hand pane
2. Under "Targets", select "Runner"
3. Select "Signing & Capabilities"

![Xcode Picture](https://i.imgur.com/A3yPsEb.png)

4. Under "Signing", select the dropdown for the team (Should currently be `Unknown Name (<My Team ID>)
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
3. Ctrl+C to cancel the operation
4. Copy your team ID, and go into the `ios` folder and copy `ExportOptions.plist.sample` to `ExportOptions.plist`
5. Open `ExportOptions.plist` and insert your team ID in the correct location (Marked with comments in the sample file)

### Step 3: Build the Project

1. In the root of the project, run `build_ipa`
2. Once completed, in the root of the project you should have an IPA file, `LunaSea.ipa`

### Step 4: Installation

1. Plug in your device
2. Open Xcode
3. In the top menu bar, `Window` -> `Devices and Simulators`
4. Under the "Installed Apps" section of your device, hit `+`
5. Select the recently built .ipa file
6. Wait for installation to complete

### Pod Install Failed?

Try executing the following in the root of the project:

```
flutter clean
rm -rf ios/Pods
rm -rf ios/.symlinks
rm -rf ios/Flutter/Flutter.framework
rm -rf ios/Flutter/Flutter.podspec
```