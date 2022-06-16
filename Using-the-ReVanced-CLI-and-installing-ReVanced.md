# Using the CLI

1. Make sure your phone is connected

```bash
adb shell exit
```

2. If you plan to use the root variant, check if you have root access

```
adb shell su -c exit
```

3. Copy the ADB device name

```bash
adb devices
```

4. Run the CLI
```bash
# Root
java -jar revanced-cli-all.jar -a some.apk -c -d device-name -o revanced.apk -b revanced-patches.jar

# Non Root
# In the case of YouTube you want to include the patch 'microg-support' with the option -i.
# The option '-i' requires you to add patches explicitly (e.g. -i 'microg-support' -i amoled ...).
java -jar revanced-cli-all.jar -a some.apk -c -d device-name -o revanced.apk -b revanced-patches.jar --install
```

> A lot of patches require the integrations which you can merge by adding the `-m` flag and passing the `integrations` file as the argument.
> If you need the list of patches available, pass in `-l`. For this command to work you MUST specify the patch bundle and APK.

If you specified an ADB device the application should now open on your device and the cli will show logs until the app is closed
