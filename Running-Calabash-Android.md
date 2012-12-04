The apk calabash android runs must be signed with `~/.android/debug.keystore`. On Linux, you can remove the existing apk signature.

    zip my.apk -d META-INF/*

Once unsigned, the apk can be resigned using jarsigner and the password `android`

    jarsigner -verbose -sigalg MD5withRSA -digestalg SHA1 -keystore ~/.android/debug.keystore my.apk androiddebugkey

If you see the following exception, make sure `META-INF` was deleted.

    jarsigner: unable to sign jar: java.util.zip.ZipException: invalid entry compressed size

An example run using Bash:

    calabash$ ANDROID_HOME=$ANDROID_HOME calabash-android run bin/my.apk

If you see `App did not start (RuntimeError)` even though it is running, set package name manually. The package name must be found in `adb shell ps`

    calabash$ PACKAGE_NAME=com.my.package ANDROID_HOME=$ANDROID_HOME calabash-android run bin/my.apk