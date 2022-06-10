# Using the CLI

1. Make sure your phone is connected and has root access

```bash
adb shell su -c exit
```
2. Copy the ADB device name

```bash
adb devices
```

3. Run the CLI

```bash
java -jar revanced-cli-all.jar -a youtube.apk -c -d device-name -o revanced.apk -p revanced-patches.jar -r -t temp
```

> A lot of patches require the integrations which you can merge by adding the `-m` flag and passing the `integrations` file as the argument.

If you specified an ADB device the application should now open on your device and the cli will show logs until the app is closed
