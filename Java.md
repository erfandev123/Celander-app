# 📱 Android WebView App - Complete Code

## Project Structure
```
app/
├── src/main/
│   ├── java/com/erfan/calendar/
│   │   └── MainActivity.java
│   ├── assets/
│   │   ├── index.html
│   │   ├── app.js
│   │   ├── style.css
│   │   ├── manifest.json
│   │   ├── sw.js
│   │   ├── icon-192.png
│   │   └── icon-512.png
│   ├── res/
│   │   ├── mipmap-hdpi/ic_launcher.png
│   │   ├── mipmap-xhdpi/ic_launcher.png
│   │   ├── mipmap-xxhdpi/ic_launcher.png
│   │   └── values/
│   │       ├── strings.xml
│   │       └── styles.xml
│   └── AndroidManifest.xml
├── build.gradle
└── settings.gradle
```

---

## AndroidManifest.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.erfan.calendar">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.VIBRATE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="Calendar"
        android:theme="@style/AppTheme"
        android:usesCleartextTraffic="true"
        android:hardwareAccelerated="true">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:configChanges="orientation|screenSize|keyboard|keyboardHidden"
            android:screenOrientation="portrait"
            android:windowSoftInputMode="adjustResize">

            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

---

## MainActivity.java

```java
package com.erfan.calendar;

import android.app.Activity;
import android.content.Intent;
import android.graphics.Bitmap;
import android.net.Uri;
import android.os.Build;
import android.os.Bundle;
import android.view.KeyEvent;
import android.view.View;
import android.view.Window;
import android.view.WindowManager;
import android.webkit.CookieManager;
import android.webkit.PermissionRequest;
import android.webkit.ValueCallback;
import android.webkit.WebChromeClient;
import android.webkit.WebResourceRequest;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import android.widget.FrameLayout;

public class MainActivity extends Activity {

    private WebView mainWebView;      // Main app (local HTML)
    private WebView youtubeWebView;   // YouTube browser (real Chrome-like)
    private FrameLayout container;
    private ValueCallback<Uri[]> fileCallback;
    private static final int FILE_CHOOSER = 100;
    private boolean isYouTubeOpen = false;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // Fullscreen, no title bar
        requestWindowFeature(Window.FEATURE_NO_TITLE);
        getWindow().setFlags(
            WindowManager.LayoutParams.FLAG_FULLSCREEN,
            WindowManager.LayoutParams.FLAG_FULLSCREEN
        );

        // Status bar transparent
        if (Build.VERSION.SDK_INT >= 21) {
            getWindow().setStatusBarColor(0x00000000);
            getWindow().getDecorView().setSystemUiVisibility(
                View.SYSTEM_UI_FLAG_LAYOUT_STABLE | View.SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN
            );
        }

        // Container
        container = new FrameLayout(this);
        setContentView(container);

        // === MAIN WEBVIEW (Local App) ===
        mainWebView = createOptimizedWebView();
        mainWebView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, WebResourceRequest request) {
                String url = request.getUrl().toString();
                // Intercept YouTube.com links - open in YouTube WebView
                if (url.contains("youtube.com") || url.contains("youtu.be")) {
                    openYouTubeBrowser(url);
                    return true;
                }
                return false;
            }
        });
        mainWebView.setWebChromeClient(createChromeClient());
        mainWebView.loadUrl("file:///android_asset/index.html");
        container.addView(mainWebView);

        // === YOUTUBE WEBVIEW (Real Browser for YouTube) ===
        youtubeWebView = createOptimizedWebView();
        youtubeWebView.setVisibility(View.GONE);

        // YouTube needs real browser user-agent to work
        String chromeUA = "Mozilla/5.0 (Linux; Android " + Build.VERSION.RELEASE +
            ") AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Mobile Safari/537.36";
        youtubeWebView.getSettings().setUserAgentString(chromeUA);

        youtubeWebView.setWebViewClient(new WebViewClient() {
            @Override
            public boolean shouldOverrideUrlLoading(WebView view, WebResourceRequest request) {
                String url = request.getUrl().toString();
                // Keep YouTube navigation inside this WebView
                if (url.contains("youtube.com") || url.contains("youtu.be") ||
                    url.contains("google.com") || url.contains("accounts.google")) {
                    return false; // Load inside
                }
                // External links open in browser
                Intent intent = new Intent(Intent.ACTION_VIEW, Uri.parse(url));
                startActivity(intent);
                return true;
            }

            @Override
            public void onPageStarted(WebView view, String url, Bitmap favicon) {
                super.onPageStarted(view, url, favicon);
            }
        });
        youtubeWebView.setWebChromeClient(createChromeClient());
        container.addView(youtubeWebView);

        // JavaScript interface to open/close YouTube from HTML
        mainWebView.addJavascriptInterface(new Object() {
            @android.webkit.JavascriptInterface
            public void openYouTube(String url) {
                runOnUiThread(() -> openYouTubeBrowser(url));
            }

            @android.webkit.JavascriptInterface
            public void closeYouTube() {
                runOnUiThread(() -> closeYouTubeBrowser());
            }
        }, "AndroidBridge");
    }

    private WebView createOptimizedWebView() {
        WebView wv = new WebView(this);
        WebSettings ws = wv.getSettings();

        // Core settings
        ws.setJavaScriptEnabled(true);
        ws.setDomStorageEnabled(true);
        ws.setDatabaseEnabled(true);
        ws.setAllowFileAccess(true);
        ws.setAllowContentAccess(true);
        ws.setMediaPlaybackRequiresUserGesture(false);

        // Performance optimization
        ws.setCacheMode(WebSettings.LOAD_DEFAULT);
        ws.setRenderPriority(WebSettings.RenderPriority.HIGH);
        ws.setLayoutAlgorithm(WebSettings.LayoutAlgorithm.TEXT_AUTOSIZING);
        ws.setLoadWithOverviewMode(true);
        ws.setUseWideViewPort(true);
        ws.setSupportZoom(false);
        ws.setBuiltInZoomControls(false);

        // Enable mixed content (http + https)
        if (Build.VERSION.SDK_INT >= 21) {
            ws.setMixedContentMode(WebSettings.MIXED_CONTENT_ALWAYS_ALLOW);
        }

        // Hardware acceleration
        wv.setLayerType(View.LAYER_TYPE_HARDWARE, null);

        // Cookies (needed for YouTube login)
        CookieManager.getInstance().setAcceptCookie(true);
        if (Build.VERSION.SDK_INT >= 21) {
            CookieManager.getInstance().setAcceptThirdPartyCookies(wv, true);
        }

        // Layout
        FrameLayout.LayoutParams params = new FrameLayout.LayoutParams(
            FrameLayout.LayoutParams.MATCH_PARENT,
            FrameLayout.LayoutParams.MATCH_PARENT
        );
        wv.setLayoutParams(params);

        return wv;
    }

    private WebChromeClient createChromeClient() {
        return new WebChromeClient() {
            // File upload support
            @Override
            public boolean onShowFileChooser(WebView webView, ValueCallback<Uri[]> callback,
                                            FileChooserParams params) {
                fileCallback = callback;
                Intent intent = params.createIntent();
                startActivityForResult(intent, FILE_CHOOSER);
                return true;
            }

            // Microphone/Camera permission
            @Override
            public void onPermissionRequest(PermissionRequest request) {
                if (Build.VERSION.SDK_INT >= 21) {
                    request.grant(request.getResources());
                }
            }

            // Fullscreen video support
            private View customView;
            @Override
            public void onShowCustomView(View view, CustomViewCallback callback) {
                customView = view;
                container.addView(view);
                mainWebView.setVisibility(View.GONE);
                youtubeWebView.setVisibility(View.GONE);
            }

            @Override
            public void onHideCustomView() {
                if (customView != null) {
                    container.removeView(customView);
                    customView = null;
                }
                if (isYouTubeOpen) {
                    youtubeWebView.setVisibility(View.VISIBLE);
                } else {
                    mainWebView.setVisibility(View.VISIBLE);
                }
            }
        };
    }

    // Open YouTube in separate WebView (no iframe blocking)
    private void openYouTubeBrowser(String url) {
        isYouTubeOpen = true;
        mainWebView.setVisibility(View.GONE);
        youtubeWebView.setVisibility(View.VISIBLE);
        if (url == null || url.isEmpty()) url = "https://m.youtube.com";
        youtubeWebView.loadUrl(url);
    }

    // Close YouTube, go back to main app
    private void closeYouTubeBrowser() {
        isYouTubeOpen = false;
        youtubeWebView.setVisibility(View.GONE);
        mainWebView.setVisibility(View.VISIBLE);
    }

    // Handle back button
    @Override
    public boolean onKeyDown(int keyCode, KeyEvent event) {
        if (keyCode == KeyEvent.KEYCODE_BACK) {
            if (isYouTubeOpen) {
                if (youtubeWebView.canGoBack()) {
                    youtubeWebView.goBack();
                } else {
                    closeYouTubeBrowser();
                }
                return true;
            }
            if (mainWebView.canGoBack()) {
                mainWebView.goBack();
                return true;
            }
        }
        return super.onKeyDown(keyCode, event);
    }

    // File chooser result
    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        if (requestCode == FILE_CHOOSER && fileCallback != null) {
            Uri[] results = null;
            if (resultCode == RESULT_OK && data != null) {
                String dataString = data.getDataString();
                if (dataString != null) results = new Uri[]{Uri.parse(dataString)};
            }
            fileCallback.onReceiveValue(results);
            fileCallback = null;
        }
    }

    // Pause/Resume WebViews
    @Override
    protected void onPause() {
        super.onPause();
        mainWebView.onPause();
        youtubeWebView.onPause();
    }

    @Override
    protected void onResume() {
        super.onResume();
        mainWebView.onResume();
        youtubeWebView.onResume();
    }

    @Override
    protected void onDestroy() {
        mainWebView.destroy();
        youtubeWebView.destroy();
        super.onDestroy();
    }
}
```

---

## res/values/styles.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <style name="AppTheme" parent="android:Theme.Material.Light.NoActionBar">
        <item name="android:windowNoTitle">true</item>
        <item name="android:windowFullscreen">true</item>
        <item name="android:windowBackground">@android:color/white</item>
        <item name="android:statusBarColor">#00000000</item>
        <item name="android:navigationBarColor">#00000000</item>
    </style>
</resources>
```

---

## res/values/strings.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">Calendar</string>
</resources>
```

---

## build.gradle (app level)

```gradle
plugins {
    id 'com.android.application'
}

android {
    namespace 'com.erfan.calendar'
    compileSdk 34

    defaultConfig {
        applicationId "com.erfan.calendar"
        minSdk 21
        targetSdk 34
        versionCode 1
        versionName "1.0"
    }

    buildTypes {
        release {
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt')
        }
        debug {
            minifyEnabled false
        }
    }

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}

dependencies {
    implementation 'androidx.appcompat:appcompat:1.6.1'
}
```

---

## HTML Side: Update openYTBrowser() for Android

Tomar `app.js` er `openYTBrowser()` function ta update koro:

```javascript
function openYTBrowser() {
    // If running inside Android WebView, use native browser
    if (window.AndroidBridge && window.AndroidBridge.openYouTube) {
        window.AndroidBridge.openYouTube('https://m.youtube.com');
        return;
    }
    // Fallback for web: use iframe
    const browser = document.getElementById('yt-browser');
    const frame = document.getElementById('yt-browser-frame');
    frame.src = 'https://m.youtube.com';
    browser.classList.add('active');
}

function closeYTBrowser() {
    if (window.AndroidBridge && window.AndroidBridge.closeYouTube) {
        window.AndroidBridge.closeYouTube();
        return;
    }
    const browser = document.getElementById('yt-browser');
    browser.classList.remove('active');
}
```

---

## 🔑 Key Points

### YouTube কেন block করে?
- YouTube iframe embed block করে (X-Frame-Options)
- WebView তে YouTube.com load করলে "browser not supported" দেখায়

### Solution:
- **আলাদা WebView** (youtubeWebView) — real Chrome user-agent দিয়ে
- YouTube মনে করবে real Chrome browser
- Video play হবে, ads skip করা যাবে, shorts দেখা যাবে
- Login ও করা যাবে (cookies enabled)

### Back Button Logic:
1. YouTube open → Back press → YouTube এ goBack
2. YouTube এ আর back নেই → Main app এ ফিরে যাবে
3. Main app এ → Normal back behavior

### Performance:
- Hardware acceleration ON
- Layer type HARDWARE
- Cache enabled
- Render priority HIGH
- No zoom controls
- Media autoplay enabled

---

## 📋 Build Steps

1. **Android Studio** install koro (https://developer.android.com/studio)
2. New Project → Empty Activity → Package: `com.erfan.calendar`
3. উপরের code গুলো respective files এ paste koro
4. `app/src/main/assets/` folder এ তোমার HTML/CSS/JS files copy koro
5. **Build → Build APK** → APK ready!

অথবা command line:
```cmd
gradlew assembleDebug
```
APK location: `app/build/outputs/apk/debug/app-debug.apk`
