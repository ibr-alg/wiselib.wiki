##Prerequisites

* Android Phone. I have only tested this on Android 2.3+ 

* [Android SDK & NDK](http://developer.android.com/sdk/index.html)

***

* [Android port](https://github.com/rraf/wiselib)

`git clone git://github.com/rraf/wiselib.git`

`cd wiselib`

`git checkout android`

Edit `wiselib.testing/external_interface/android/android_types.h` to make sure you use the right interface for your device. You can use [OS Monitor](https://play.google.com/store/apps/details?id=com.eolwral.osmonitor) to see which is your wireless interface.

`cd apps/android_apps/jni`

Edit `Android.mk` to make sure `WISELIB_PATH` point to the right place.

`/path/to/android/ndk/ndk-build`

This creates a shared library.

Now build the Android application install it on your device. You can find more info [here](http://developer.android.com/tools/workflow/index.html).
