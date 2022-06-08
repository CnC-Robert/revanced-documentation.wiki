# Using the CLI

Place all the required files including the YouTube apk in the same directory.

Make sure your phone is connected and has root access

```bash
adb shell su -c exit
```
Then copy the ADB device name

```bash
adb devices
```

Then execute the CLI

```bash
java -jar revanced-cli-all.jar -a youtube.apk -c -d device-name -o revanced.apk -p revanced-patches.jar -r -t temp
```

If you specified an ADB device YouTube should now open on your phone and the cli will show logs until the app is closed
