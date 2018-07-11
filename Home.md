### Web module

**## How to use it?**
Gradle:
***
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}

dependencies {
    ...
    implementation 'com.github.BabychEv:OfflineWebModule-Android:0.1.+'
}

Manifest:
***
1)
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />

2)
<activity
    android:name="com.webmodule.offlinemodule.FullscreenActivity"
    android:theme="@style/AppTheme.NoActionBar">
</activity>

Assets: 
***
Just add all Your assets files for first app start.

Example:
***
Just add:
OfflineModuleBilder.startWebModule(this, "Your URL here");

