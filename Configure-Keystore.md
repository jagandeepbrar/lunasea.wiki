### Step 0: Prerequisites

- Flutter installed
- Android Studio installed
- Java installed and added to PATH
- Very basic Terminal knowledge
- A text editor (Built-in TextEdit should work fine, but I use VSCode)

### Step 1: Create a Keystore

Open a terminal window, and run the following command to build an Android keystore:

```shell
keytool -genkey -v -keystore ~/lunasea.jks -keyalg RSA -keysize 2048 -validity 10000 -alias lunasea
```

The key parts to change (if you want) are `-keystore ~/lunasea.jks` and `-alias lunasea`.
- For `-keystore`, this is where the keystore will be created. In my example I create it at the root of my home directory, with the name `lunasea.jks`. _The file must have the extension `.jks`_.
- For `-alias`, this is an internal alias for the keystore. You can name it anything you like, or just keep it as `lunasea`.

The generation will ask you for some basic information, as well as a password. Please ensure you do not forget this password because you will need it in the next step.

![Keystore Generation](https://i.imgur.com/i78IIbg.png)

### Step 2: Add Keystore Information

In the root of the project, enter the `android` folder and copy your previously generated `*.jks` keystone into this folder, and name it `key.jks`.

In the same folder, open `key.properties.sample`. Here you will enter the **FULL PATH** to your keystore (do not use relative paths or shortcuts like `~`), the password that was used in step 1, etc.

- `storePassword`: Password from step 1
- `keyPassword`: Same password from step 1
- `keyAlias`: The chosen alias from step 1
- `storeFile`: Keep it as `../key.jks`

Save the file as `key.properties` inside of `<project root>/android`.

![Keystore Properties](https://i.imgur.com/4wodSN6.png)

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