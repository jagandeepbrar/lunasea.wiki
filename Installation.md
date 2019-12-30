> A more fleshed-out installation guide with images will be added soon!

### Step 0: Prerequisites

- A MacOS machine
- Flutter installed
- Xcode installed
- An Apple ID

### Step 1: Add Your Personal Signing Profile

1. Go into the `ios` folder, and open `Runner.xcworkspace` in Xcode.
2. Select "Runner" in the left-hand pane
3. Select "Signing & Capabilities"
4. Change the team to your account
5. Create a unique bundle identifier (Be careful, as you can only create 10 every week with a personal free account)

### Step 2: Set Team Profile

1. Run `flutter build ios` in the root of the project
2. Wait for the following line: `Automatically signing iOS for device deployment using specified development team in Xcode project: <YOUR TEAM ID>`
3. Ctrl+C to cancel the operation
4. Copy your team ID, and go into the `ios` folder and copy `ExportOptions.plist.sample` to `ExportOptions.plist`
5. Open `ExportOptions.plist` and insert your team ID in the correct location (Marked with comments in the sample file)

### Step 3: Build the project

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