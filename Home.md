**Web module**

_How to use it?_

**Gradle:**
<pre><code>allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}</code></pre>
<pre><code>
dependencies {
    ...
    implementation 'com.github.BabychEv:OfflineWebModule-Android:0.1.+'
}</code></pre>
***

**Manifest:** 

_Pepmissions_
1. "android.permission.INTERNET"
2. "android.permission.ACCESS_NETWORK_STATE"
3. "android.permission.WRITE_EXTERNAL_STORAGE"
4. "android.permission.READ_EXTERNAL_STORAGE"

_Activity_

Add:       
 android:name="com.webmodule.offlinemodule.FullscreenActivity"       
 android:theme="@style/AppTheme.NoActionBar"
***

**Assets:**
Just add all Your assets files for first app start.
***

**Example:**
Just add:
OfflineModuleBilder.startWebModule(this, "Your URL here");

