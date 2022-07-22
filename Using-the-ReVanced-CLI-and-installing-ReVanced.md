# Using the CLI

1. Make sure your phone is connected

```bash
adb shell exit
```

2. If you plan to use the root variant, check if you have root access

```bash
adb shell su -c exit
```

3. Copy the ADB device name

```bash
adb devices
```

4. Run the CLI

For a full list of commands
```bash
java -jar revanced-cli.jar --help
```

### Non-root

Patch `stock.apk` and install it to `<device-id>`
```bash
java -jar revanced-cli.jar -a stock.apk -o revanced.apk -b revanced-patches.jar -m integrations.apk -d <device-id> -c
```

### Root

In the case of YouTube the root variant requires you to exclude the `microg-support` patch.
\
Patch `stock.apk`, exclude the `microg-support` patch and mount the apk on `<device-id>`
```bash
java -jar revanced-cli.jar -a stock.apk -o revanced.apk -b revanced-patches.jar -e microg-support -m integrations.apk -d <device-id> --mount -c
```

If you specified an ADB device the application should now open on your device and the CLI will show logs until the app is closed.

**If you encounter any issues please look at the [common issues](Common-issues) before asking questions.**