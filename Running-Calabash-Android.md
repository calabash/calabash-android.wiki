The apk calabash android runs must be signed with `~/.android/debug.keystore`. On Linux, you can remove the existing apk signature.

    zip my.apk -d META-INF/*

Once unsigned, the apk can be resigned using jarsigner and the password `android`

    jarsigner -verbose -sigalg MD5withRSA -digestalg SHA1 -keystore ~/.android/debug.keystore my.apk androiddebugkey

If you see the following exception, make sure `META-INF` was deleted.

    jarsigner: unable to sign jar: java.util.zip.ZipException: invalid entry compressed size

The [new](https://github.com/calabash/calabash-android/commit/147b364663571983c4215dc9c53e4d1cada04e38) `calabash-android resign <apk>` command does the above in a cross platform manner.

An example run using Bash. Make sure `export ANDROID_HOME=/path/to/android-sdk-linux` is in `~/.bashrc`

    calabash$ calabash-android run bin/my.apk

If `debug.keystore` is missing, it be [recreated](http://developer.android.com/tools/publishing/app-signing.html#cert) in ANDROID_HOME with the [following command](http://stackoverflow.com/a/4055893):

    keytool -genkey -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android -keyalg RSA -keysize 2048 -validity 10000 -dname "CN=Android Debug,O=Android,C=US"