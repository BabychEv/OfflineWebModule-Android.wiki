**Web module**

_How to use it?_
**Gradle:**
***
<pre><code>
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
</code></pre>
<pre><code>
dependencies {
    ...
    implementation 'com.github.BabychEv:OfflineWebModule-Android:0.1.+'
}
</code></pre>

**Manifest:**
***
1) <pre><code><uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" /></code></pre>

2)<pre><code><activity
    android:name="com.webmodule.offlinemodule.FullscreenActivity"
    android:theme="@style/AppTheme.NoActionBar">
</activity></code></pre>

**Assets: **
***
Just add all Your assets files for first app start.

**Example:**
***
Just add:
OfflineModuleBilder.startWebModule(this, "Your URL here");

