### Step 0: Prerequisites

- A MacOS machine 
- Flutter installed
- Xcode installed
- An Apple ID
- Very basic Terminal knowledge
- A text editor (Built-in TextEdit should work fine, but I use VSCode)

### Step 1: Add Your Personal Signing Profile

Go into the `ios` or `macos` folder, and open `Runner.xcworkspace` in Xcode (Ensure you do not open `Runner.xcodeproj` as it will not compile using this file).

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

### Notes

- If using a paid developer profile, the application will remain valid for **365 days**.
- If using a free developer profile, the application will remain valid for **7 days**.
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