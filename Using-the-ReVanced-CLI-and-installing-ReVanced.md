# Using the CLI

- Make sure your phone is connected and has root access

```bash
adb shell su -c exit
```
- Copy the ADB device name

```bash
adb devices
```

- Execute the CLI

```bash
java -jar revanced-cli-all.jar -a youtube.apk -c -d device-name -o revanced.apk -p revanced-patches.jar -r -t temp
```

If you specified an ADB device the application should now open on your device and the cli will show logs until the app is closed
