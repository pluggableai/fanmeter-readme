# Pluggable's Fanmeter SDK for Android apps

The Fanmeter SDK is the one responsible for enabling Fanmeter in any mobile application. It is a simple plug-&-play SDK that makes available a set of methods that can be used to allow users to participate in activations such as the FAN OF THE MATCH or the SUPER FAN.

## Table of Contents

+ [Overview](#overview)
+ [Requirements](#requirements)
  + [Minimum versions](#minimum-versions)
  + [Permissions](#permissions)
  + [Google Play policy declarations](#google-play-policy-declarations)
+ [Getting Started](#getting-started)
  + [1. Install the SDK](#1-install-the-sdk)
  + [2. Set up push notifications](#2-set-up-push-notifications)
  + [3. Initialize the SDK](#3-initialize-the-sdk)
  + [4. Handle Fanmeter notifications](#4-handle-fanmeter-notifications)
+ [Plug-&-Play UI](#plug--play-ui)
  + [5. Add the Fanzone screen](#5-add-the-fanzone-screen)
    + [Option 1: the SDK loads the Fanzone](#option-1-the-sdk-loads-the-fanzone)
    + [Option 2: your app loads the Fanzone](#option-2-your-app-loads-the-fanzone)
  + [6. Open the Fanzone from your app](#6-open-the-fanzone-from-your-app)
  + [7. Enable FanCashback (optional)](#7-enable-fancashback-optional)
+ [Build your own UI](#build-your-own-ui)
  + [5. Get the event](#5-get-the-event)
  + [6. Build your event screen](#6-build-your-event-screen)
  + [7. Listen to the user's participation (optional)](#7-listen-to-the-users-participation-optional)
+ [Reference](#reference)
  + [Methods](#methods)
  + [Return codes](#return-codes)
  + [Participation states](#participation-states)

## Overview

There are two possible types of integration. One is plug-&-play and uses the Fanzone, Pluggable's web-based activation interface, that you present to your users for them to participate in Fanmeter events. If, on the other hand, you wish to create your own Fanmeter UI, you will follow a "build your own UI" approach.

  1. **[Plug-&-Play UI](#plug--play-ui)** (recommended): you want everything automated (including the Fanzone view);

  2. **[Build your own UI](#build-your-own-ui)**: you want to handle the conditions yourself and develop your own UI (calling the *startService*, *stopService*, and *isServiceRunning* methods).

Both integrations start by meeting the [Requirements](#requirements) and following the [Getting Started](#getting-started) steps (1 to 4). Then, follow the steps of the integration you chose. Every step is required, unless marked as optional.

## Requirements

### Minimum versions

This SDK requires a minimum **minSdk** version of **23** and a minimum **compileSdk** version of **34**. Make sure your app's `build.gradle` file has `minSdk 23` and `compileSdk 34`, or higher, configured.

### Permissions

The SDK already declares, in its own manifest, every permission it relies on (internet, the data sync foreground service, and the fine, coarse and background location), so they are merged into your app's manifest automatically.

Push notification permission is required to inform the user that a foreground service is running, and must be requested by your app (see [step 2](#2-set-up-push-notifications)).

Location permission is necessary for fans to participate in geo-restricted events, but you do not need to request it yourself: whenever a service is started with an `Activity` (see [step 6](#6-build-your-event-screen) of the Build your own UI) or from the Fanzone (see [step 5](#5-add-the-fanzone-screen) of the Plug-&-Play UI), the SDK asks the user for the missing location permissions and to turn on the GPS, showing its own localized dialogs.

### Google Play policy declarations

When publishing to the Google Play Store an app that integrates Fanmeter, you are required to fill a **Policy Declaration** justifying two sensitive permissions Fanmeter relies on: the **Data Sync foreground service** and **background location**.

#### Foreground Service (Data Sync)

Fanmeter is required to use a **Data Sync foreground service** to communicate non-intrusive sensor data with Pluggable's server. Since API 34 of Android, when publishing an app that uses such services, you must justify the need for it. You will be asked the question "*What tasks require your app to use the FOREGROUND_SERVICE_DATA_SYNC permission?*". There, you should:

1. Select the option **OTHER** in **Other tasks**;

2. Provide the following video link:

    ```text
    https://youtu.be/w4d7Pgksok0
    ```

3. Provide the following description:

    ```text
    Fanmeter is an Android SDK, incorporated in this app, that uses a Data Sync foreground service to communicate non-intrusive sensor data with Pluggable servers, which are used to quantify the engagement of the user in real-time. The foreground service must start as soon as the user opts to participate in the event (so that it can collect and communicate data) and must keep running until the user himself decides to terminate his/her participation.
    ```

#### Access Background Location

Fanmeter relies on **background location** to guarantee that only fans physically present at the venue can participate, and to keep validating that presence throughout the whole match without forcing the fan to keep the app open. When publishing an app that requests the `ACCESS_BACKGROUND_LOCATION` permission, Google Play requires a **Background Location Policy Declaration**, where you must justify the feature with the app purpose, the reason background access is needed, and a demonstration video:

1. Provide the **app purpose**:

    ```text
    This app powers the FAN OF THE MATCH, a digital activation that identifies and quantifies the fans who show the most support during a match by measuring emotional engagement through non-intrusive smartphone sensors. To ensure that only fans physically present at the venue can participate, continuous location validation is essential. This verification must be maintained throughout the entire match, guaranteeing that participation is exclusive to attendees at the venue.
    ```

2. Justify **why background location is required**:

    ```text
    Since events can last hours, it is essential that fans can participate even when they are not actively using the app. Without background location, they would be forced to continuously interact with the app, which goes against the essence of the FAN OF THE MATCH - allow fans to engage naturally and immerse without distractions. Background location access is fundamental, ensuring a seamless and fair experience by enabling participation without interrupting the enjoyment of the match.
    ```

3. Provide a demonstration video link (either of the following):

    ```text
    https://youtu.be/w4d7Pgksok0
    https://www.youtube.com/watch?v=6trJOoCGfGU
    ```

## Getting Started

### 1. Install the SDK

The [Fanmeter SDK](https://central.sonatype.com/artifact/io.github.pluggableai/fanmeter) is published in Maven Central. To import it, check the latest version and add it to the dependencies of your app's `build.gradle` file:

```gradle
dependencies {
    // ...
    implementation 'io.github.pluggableai:fanmeter:5.1.0'
}
```

Then, sync your project with the Gradle files. The libraries the SDK depends on are resolved automatically.

**NOTE**: The examples in this guide are in Kotlin, but the SDK can also be used from Java apps. In Java:
  * Call the `EntryPoint` methods through its instance - `EntryPoint.INSTANCE.initialize(...)` instead of `EntryPoint.initialize(...)`;
  * Pass every parameter, including the optional ones (as `null`);
  * End every callback with `return Unit.INSTANCE;` (from `kotlin.Unit`).

```java
EntryPoint.INSTANCE.execute(this, getIntent().getExtras(), null, (code, eventId) -> {
    if(eventId != null) {
        openFanzone(eventId);
    }
    return Unit.INSTANCE;
});
```

### 2. Set up push notifications

Fanmeter notifications reach your app through [Firebase Cloud Messaging (FCM)](https://firebase.google.com/docs/cloud-messaging/android/get-started) - if not done already, integrate it. A complete, step-by-step tutorial is available in [Firebase's official documentation](https://firebase.google.com/docs/cloud-messaging).

Then, ask for the push notification permission (only required from Android 13 onwards):

```kotlin
private val requestPermissionLauncher = registerForActivityResult(
    ActivityResultContracts.RequestPermission()
) { isGranted ->
    Log.d(TAG, "Push notification permission granted: $isGranted")
}

private fun askNotificationPermission() {
    if(Build.VERSION.SDK_INT < Build.VERSION_CODES.TIRAMISU) return
    if(ContextCompat.checkSelfPermission(this, Manifest.permission.POST_NOTIFICATIONS) != PackageManager.PERMISSION_GRANTED) {
        requestPermissionLauncher.launch(Manifest.permission.POST_NOTIFICATIONS)
    }
}
```

You are also **required to subscribe the user to FCM topics** so that the user can receive Fanmeter notifications. Each team has its own topic, named `fan_of_the_match_` followed by the team's code (the list of your teams' topics is provided by Pluggable), and a user only receives the Fan of the Match notifications of the topics they are subscribed to:

  * **Single-team app**: subscribe every user to that team's topic;
  * **Multi-team app** (e.g. a league or a multi-sport club): subscribe the user to a team's topic when they pick that team in your app, and unsubscribe when they drop it.

This can be done, for example, in your main activity, where you can also get the user's FCM token (to pass as `fcmToken` in step 3) - to know when it changes, override `onNewToken` in your `FirebaseMessagingService` (step 4):

```kotlin
// The topics of the teams the user picked in your app, from the list
// provided by Pluggable.
val pickedTeamTopics = listOf("fan_of_the_match_TEAM_A", "fan_of_the_match_TEAM_B")
// Subscribe to the topic of each team the user picked.
pickedTeamTopics.forEach { topic ->
    Firebase.messaging.subscribeToTopic(topic).addOnCompleteListener { task ->
        Log.d(TAG, "Subscribed to topic $topic: ${task.isSuccessful}")
    }
}
// And unsubscribe when the user drops a team.
Firebase.messaging.unsubscribeFromTopic("fan_of_the_match_TEAM_A")

// Get user's FCM token.
FirebaseMessaging.getInstance().token.addOnCompleteListener { task ->
    if(task.isSuccessful) {
        Log.d(TAG, "TOKEN is: ${task.result}")
    }
}
```

To customize the used notification icon, just add the desired icon in the Android's drawable folder and name it **ic_push_app_icon**. Otherwise, a default icon, not related to your app, will be used.

**NOTE**: To receive messages & notifications a real device is recommended.

### 3. Initialize the SDK

The `initialize` method is responsible for initializing the SDK and must be invoked before using any other method (a possible approach is to invoke it in the app's main activity). It returns, in its callback, an auth token on success, or null otherwise.

```kotlin
import com.pluggableai.fanmeter.EntryPoint

private const val YOUR_COMPANY_NAME: String = "companyName"
private const val YOUR_COMPANY_KEY: String = "AAAA-BBBB-CCCC-DDDD"
private const val USER_ID: String = "externalUserId"
private const val TOKEN_ID: String = "externalTokenId"
private const val USERNAME: String = "username"
private const val USER_EMAIL: String = "externalUserEmail"
private const val FCM_TOKEN: String = "fcm_token"
private const val FANMETER_LOG: Boolean = false

// ...
// Plug-&-Play UI, Option 2 of step 5: keep the auth token at a scope both your init flow and the
// Fanzone view can reach, since your app loads the Fanzone page with it. Option 1 does not need it.
private var authToken: String? = null

val initializeDataMap = mapOf(
    "companyName" to YOUR_COMPANY_NAME,
    "companyKey" to YOUR_COMPANY_KEY,
    "externalUserId" to USER_ID,
    "externalTokenId" to TOKEN_ID,
    // Optional:
    "username" to USERNAME,
    "externalUserEmail" to USER_EMAIL,
    "fcmToken" to FCM_TOKEN
)

// When the Fanmeter SDK is initialized, it initializes all company and user data.
EntryPoint.initialize(
    applicationContext,
    initializeDataMap,
    FANMETER_LOG
) { token ->
    Log.d(TAG, "EntryPoint.initialize: $token")
    authToken = token
}
```

Where - required keys:
  * companyName, the name of your company in Fanmeter;
  * companyKey, your company's license key;
  * externalUserId, the user identifier in your db (can be the username, the uuid, ...);
  * externalTokenId, the individual smartphone identifier (allows for the same account in different devices).

Optional keys (the map does not take null values, so leave out the ones you do not have):
  * username, the user's display name;
  * externalUserEmail, the user's email;
  * fcmToken, the FCM token id of the user.

Additional parameters:
  * applicationContext, the application context;
  * FANMETER_LOG, enables additional logging.

### 4. Handle Fanmeter notifications

The `execute` method is called when a Fanmeter notification is tapped. Tapping either the push displayed by the system or the local notification launched by `launchFanmeterNotification` (below) opens your app's launcher activity (unless a NOTIFICATION_CLASS_RESPONSE is set) with the notification data as the intent's extras, so a single handler covers both. It does not open any view itself - its callback returns a `(code, eventId)` pair and, when `eventId` is not null, your app is responsible for opening the screen of that event: the Fanzone, in the Plug-&-Play UI, or your own event screen, in the Build your own UI.

Call it both when the activity is created, for when the tap launched the app, and in `onNewIntent`, for when the activity was already running. Since the Fanzone needs the SDK initialized, on creation call it once `initialize` has returned. When the activity was not opened by a Fanmeter notification, `execute` just returns an error code (e.g., -91) and nothing happens.

```kotlin
import com.pluggableai.fanmeter.EntryPoint

class MainActivity : ComponentActivity() {

    // ...

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // ...
        EntryPoint.initialize(applicationContext, initializeDataMap, FANMETER_LOG) { token ->
            authToken = token
            // The app may have been launched by a tap on a Fanmeter notification.
            handleFanmeterNotification(intent)
        }
    }

    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        setIntent(intent)
        // A Fanmeter notification was tapped while the activity was already running.
        handleFanmeterNotification(intent)
    }

    private fun handleFanmeterNotification(intent: Intent?) {
        EntryPoint.execute(
            this,
            intent?.extras,
            null
        ) { code, eventId ->
            Log.d(TAG, "EntryPoint.execute: $code, $eventId")
            // `execute` does not open any view - when an eventId is returned, your app
            // is responsible for opening the screen of that event.
            if(eventId != null) {
                // Plug-&-Play UI (step 5). In the Build your own UI, open your own event screen instead.
                openFanzone(eventId)
            }
        }
    }
}
```

Where:
  * this, is the activity context;
  * extras (`intent?.extras`), the data received with the tapped notification;
  * NOTIFICATION_CLASS_RESPONSE (`null` above), the name of the activity to open - example: "com.company.activities.SearchActivity". When set, `execute` opens that activity itself and returns a null `eventId`.

Also, since Android does not display the notifications that arrive while the app is in the foreground, the `launchFanmeterNotification` method launches them as a local notification. For that, in your app's manifest, inside the application tag, add a service that extends `FirebaseMessagingService` (if you do not have one yet):

```xml
<service
    android:name=".notifications.MyFirebaseMessagingService"
    android:exported="false">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>
</service>
```

The service should override the `onMessageReceived` callback and call `launchFanmeterNotification`. It must handle any message within 20 seconds of receipt (10 seconds on Android Marshmallow) - the Fanmeter SDK respects these limits and executes in milliseconds, so make sure you don't add any extra processing that consumes the available computation time.

```kotlin
import android.util.Log
import com.google.firebase.messaging.FirebaseMessagingService
import com.google.firebase.messaging.RemoteMessage
import com.pluggableai.fanmeter.EntryPoint

class MyFirebaseMessagingService : FirebaseMessagingService() {

    companion object {
        private const val TAG: String = "MyFirebaseMessagingService"
    }

    override fun onMessageReceived(remoteMessage: RemoteMessage) {
        // Fanmeter pushes carry their payload in the data map.
        if(remoteMessage.data.isEmpty()) return
        EntryPoint.launchFanmeterNotification(
            this,
            remoteMessage.data,
            null
        ) {
            Log.d(TAG, "EntryPoint.launchFanmeterNotification: $it")
        }
    }

    // Listen to whether the user's FCM token changes.
    override fun onNewToken(token: String) {
        Log.d(TAG, "TOKEN refreshed to: $token")
    }
}
```

Where:
  * notificationData (`remoteMessage.data`), is the remote data received with the notification;
  * NOTIFICATION_CLASS_RESPONSE (`null` above), the name of the activity that is opened when the user taps the notification - example: "com.company.activities.SearchActivity" (null opens the app's launcher activity).

The possible `code` values are listed in the [Return codes](#return-codes).

## Plug-&-Play UI

### 5. Add the Fanzone screen

Fanzone is Pluggable's web-based activation interface - it is the view you present to your fans. It opens on one of two pages, depending on how the user got there:

  * the **Fanzone home**, opened from your app itself (from a button, a banner and/or a navbar item);
  * the **Fan of the Match page**, opened from a tapped Fanmeter notification, using the event id that `execute` returned.

On both pages, you set:

  * the language (required) the Fanzone is shown in - `pt`, `en` or `es`;
  * the team the Fanzone is opened with, using **your own id** for that team (the one your app already uses) - Pluggable maps it to the right content:
    * **Single-team app**: not needed - the Fanzone opens with your team;
    * **Multi-team app** (e.g. a league or a multi-sport club): required - pass the team the user picked in your app (the same one whose topic they are subscribed to, see step 2).

There are two ways to load the Fanzone in your app:

  1. **[Option 1: the SDK loads the Fanzone](#option-1-the-sdk-loads-the-fanzone)** (recommended, since version 5.1.0): you give the SDK the page, the language and the team, and it builds the Fanzone URL and sends the auth token itself;
  2. **[Option 2: your app loads the Fanzone](#option-2-your-app-loads-the-fanzone)**: your app builds the Fanzone URL and sends the auth token returned by `initialize`.

In both, show the Fanzone in a `WebView` with the Fanmeter WebView client (`FanmeterWebViewClient`) and the Fanmeter JavaScript bridge (`FanmeterWebInterface`) installed. Rules to keep in mind:

  * Use the `FanmeterWebViewClient`: with the default one, when the system reclaims the WebView's renderer, Android kills the whole app process - and the running Fanmeter service with it. If you need a client of your own, extend `FanmeterWebViewClient` (or, if you cannot replace the existing one, call `FanmeterWebViewClient.protect(webView)` after it is set);
  * Call `FanmeterWebViewClient.destroy(webView)` in the Activity's `onDestroy`;
  * Add the `FanmeterWebInterface` **before** loading the Fanzone, with the name `FanmeterBridge`, and pass it the `Activity` itself, which the SDK uses to ask for the location permissions and to turn on the GPS;
  * **Do not render a native header or close button around the WebView**: the Fanzone has its own, which finishes the Activity. If the WebView is not the whole Activity (e.g., a Fragment), pass an `onClose` callback to `FanmeterWebInterface`, which is invoked instead.

When the host is a `ComponentActivity` (such as `AppCompatActivity`), the system back walks the Fanzone's own navigation first and then leaves the screen.

#### Option 1: the SDK loads the Fanzone

`FanmeterWebInterface.loadFanzone` loads the Fanzone in your `WebView`. It takes:

  * `webView`, the Fanzone's `WebView`, with the client and the bridge already set;
  * `configuration`, a `FanzoneConfiguration` with the `language`, the `companyTeamId` (your own team id) and, to open the Fan of the Match activation of an event, the `eventId` - without it, the Fanzone home is opened;
  * `onError` (optional), called on the main thread when the Fanzone cannot be loaded, with one of the codes listed in the [Return codes](#return-codes). As the page did not load, it has no close button: close the Fanzone there.

```kotlin
import android.os.Bundle
import android.util.Log
import android.webkit.WebView
import androidx.activity.ComponentActivity
import com.pluggableai.fanmeter.FanmeterWebInterface
import com.pluggableai.fanmeter.FanmeterWebViewClient
import com.pluggableai.fanmeter.FanzoneConfiguration

class FanzoneActivity : ComponentActivity() {

    companion object {
        private const val TAG = "FanzoneActivity"
        // The language and the team the Fanzone is opened with (the team is only
        // needed in a multi-team app - set it to null otherwise).
        const val FANZONE_LANG = "en"
        val FANZONE_COMPANY_TEAM_ID: Int? = YOUR_TEAM_ID
        const val EXTRA_EVENT_ID = "eventId"
    }

    private var webView: WebView? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val webView = WebView(this)
        // 1. Use the Fanmeter client, closing the screen if the system reclaims the WebView's renderer.
        webView.webViewClient = FanmeterWebViewClient {
            this.webView = null
            finish()
        }
        webView.settings.javaScriptEnabled = true
        // 2. Install the Fanmeter bridge, exposed to the page as window.FanmeterBridge.
        webView.addJavascriptInterface(FanmeterWebInterface(this, webView), "FanmeterBridge")
        // 3. Let the SDK load the Fanzone: the FOTM page of the event, when one is given, or the home.
        val eventId = if(intent.hasExtra(EXTRA_EVENT_ID)) intent.getLongExtra(EXTRA_EVENT_ID, 0) else null
        val configuration = FanzoneConfiguration(FANZONE_LANG, FANZONE_COMPANY_TEAM_ID, eventId)
        FanmeterWebInterface.loadFanzone(webView, configuration) { code ->
            Log.d(TAG, "FanmeterWebInterface.loadFanzone: $code")
            finish()
        }
        setContentView(webView)
        this.webView = webView
    }

    override fun onDestroy() {
        // 4. Tear the WebView down.
        webView?.let { FanmeterWebViewClient.destroy(it) }
        webView = null
        super.onDestroy()
    }
}
```

Do not forget to declare it in your app's manifest, inside the application tag:

```xml
<activity
    android:name=".FanzoneActivity"
    android:exported="false" />
```

Then, open it with a small helper, used both from your app (step 6) and from a tapped notification (step 4). It also prevents multiple openings of the Fanzone view:

```kotlin
// Opens the Fanzone home page (from a button/banner/navbar) or the FOTM page (from a tapped notification).
private fun openFanzone(eventId: Long? = null) {
    val intent = Intent(this, FanzoneActivity::class.java)
    eventId?.let { intent.putExtra(FanzoneActivity.EXTRA_EVENT_ID, it) }
    // Prevents a second Fanzone from being opened on top of one that is already on screen.
    intent.addFlags(Intent.FLAG_ACTIVITY_SINGLE_TOP)
    startActivity(intent)
}
```

`EntryPoint.initialize` (step 3) must have run before the Fanzone opens. The SDK loads the Fanzone with the auth token it keeps, and asks the server for a new one when it has expired.

To reload the Fanzone, call `loadFanzone` again rather than `WebView.reload()`, so the auth token is sent again. When the system reclaims the WebView's renderer, the `WebView` is destroyed: to show the Fanzone again, create a new `WebView` and call `loadFanzone` on it.

#### Option 2: your app loads the Fanzone

Load the Fanzone with the auth token returned by `initialize` (as an `Authorization: Bearer` header). These are the URLs of the two pages:

  * `https://data.fanofthematch.ai/fanzone/` - the **Fanzone home**;
  * `https://data.fanofthematch.ai/fanzone/fotm?eventId=EVENT_ID` - the **Fan of the Match activation for one event**.

Both URLs take two query parameters: `lang`, the language (required), and `companyTeamId`, the team (see above). For example, `https://data.fanofthematch.ai/fanzone/?lang=en&companyTeamId=YOUR_TEAM_ID` or `https://data.fanofthematch.ai/fanzone/fotm?eventId=EVENT_ID&lang=en&companyTeamId=YOUR_TEAM_ID`. The auth token always goes in the header, never in the URL.

```kotlin
import android.os.Bundle
import android.webkit.WebView
import androidx.activity.ComponentActivity
import com.pluggableai.fanmeter.FanmeterWebInterface
import com.pluggableai.fanmeter.FanmeterWebViewClient

class FanzoneActivity : ComponentActivity() {

    companion object {
        const val FANZONE_URL = "https://data.fanofthematch.ai/fanzone/"
        // The language and the team the Fanzone is opened with (the team is only
        // needed in a multi-team app - drop it from FANZONE_PARAMS otherwise).
        const val FANZONE_LANG = "en"
        const val FANZONE_COMPANY_TEAM_ID = "YOUR_TEAM_ID"
        const val FANZONE_PARAMS = "lang=$FANZONE_LANG&companyTeamId=$FANZONE_COMPANY_TEAM_ID"
        const val EXTRA_URL = "url"
        const val EXTRA_TOKEN = "token"
    }

    private var webView: WebView? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val webView = WebView(this)
        // 1. Use the Fanmeter client, closing the screen if the system reclaims the WebView's renderer.
        webView.webViewClient = FanmeterWebViewClient {
            this.webView = null
            finish()
        }
        webView.settings.javaScriptEnabled = true
        // 2. Install the Fanmeter bridge, exposed to the page as window.FanmeterBridge.
        webView.addJavascriptInterface(FanmeterWebInterface(this, webView), "FanmeterBridge")
        // 3. Load the Fanzone URL, passing the token returned by initialize.
        val headers = mapOf("Authorization" to "Bearer ${intent.getStringExtra(EXTRA_TOKEN) ?: ""}")
        webView.loadUrl(intent.getStringExtra(EXTRA_URL) ?: "$FANZONE_URL?$FANZONE_PARAMS", headers)
        setContentView(webView)
        this.webView = webView
    }

    override fun onDestroy() {
        // 4. Tear the WebView down.
        webView?.let { FanmeterWebViewClient.destroy(it) }
        webView = null
        super.onDestroy()
    }
}
```

Declare it in your app's manifest, as in Option 1. Then, open it with a small helper, used both from your app (step 6) and from a tapped notification (step 4). It also prevents multiple openings of the Fanzone view:

```kotlin
// Opens the Fanzone home page (from a button/banner/navbar) or the FOTM page (from a tapped notification).
private fun openFanzone(eventId: Long? = null) {
    if(authToken == null) {
        Log.d(TAG, "Cannot open the Fanzone without an auth token - initialize first.")
        return
    }
    var url = "${FanzoneActivity.FANZONE_URL}?${FanzoneActivity.FANZONE_PARAMS}"
    if(eventId != null) {
        url = "${FanzoneActivity.FANZONE_URL}fotm?eventId=$eventId&${FanzoneActivity.FANZONE_PARAMS}"
    }
    val intent = Intent(this, FanzoneActivity::class.java)
    intent.putExtra(FanzoneActivity.EXTRA_URL, url)
    intent.putExtra(FanzoneActivity.EXTRA_TOKEN, authToken)
    // Prevents a second Fanzone from being opened on top of one that is already on screen.
    intent.addFlags(Intent.FLAG_ACTIVITY_SINGLE_TOP)
    startActivity(intent)
}
```

The auth token returned by `initialize` is valid for 24 hours. If your app may stay open for longer, call `initialize` again before opening the Fanzone, so that it loads with a new token.

### 6. Open the Fanzone from your app

From a button, a banner or a navbar item, open the Fanzone home:

```kotlin
openFanzone()
```

### 7. Enable FanCashback (optional)

FanCashback is the Fanzone activation where fans earn cashback (FanCoins) on their purchases by scanning the QR code of their invoices. The Fanzone reads the QR code with the device camera, which the `WebView` only opens when two things are in place:

1. Declare the camera permission in your app's manifest - the SDK does not declare it, so that it does not reach the apps that do not use FanCashback. Declare the camera as not required too, otherwise Google Play hides your app from the devices without one:

    ```xml
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-feature android:name="android.hardware.camera" android:required="false" />
    ```

2. Set the Fanmeter chrome client (`FanmeterWebChromeClient`) on the Fanzone's `WebView`, next to the `FanmeterWebViewClient` (step 5):

    ```kotlin
    import com.pluggableai.fanmeter.FanmeterWebChromeClient

    // ...
    webView.webViewClient = FanmeterWebViewClient { /* ... */ }
    // Grants the camera to the Fanzone.
    webView.webChromeClient = FanmeterWebChromeClient(this)
    ```

You do not need to request the camera permission yourself: the first time the Fanzone opens the camera, the SDK asks the user for it. The `WebView` is only given the camera - any other request, such as the microphone, is denied.

Rules to keep in mind:

  * Without the client, Android's default one denies the camera to the page, even when your app holds the permission;
  * Pass it the `Activity` itself, which the SDK uses to ask for the camera permission;
  * If you need a chrome client of your own (e.g., for the page loading progress or file choosers), extend `FanmeterWebChromeClient` instead of `WebChromeClient`.

## Build your own UI

### 5. Get the event

The `getEventData` method is used to obtain the full data of a particular Fanmeter event, in a `JSONObject`, including the defined rewards and leaderboard classifications, if existing. If null, or not provided, this returns the closest event to date:

```kotlin
private const val EVENT_NAME: String = "Round 1 2025-2026"

// After initialized, you will be able to use the SDK methods.
EntryPoint.getEventData(
    applicationContext,
    EVENT_NAME
) { eventData ->
    val eventId = eventData.optLong("eventId", -99)
    Log.d(TAG, "EntryPoint.getEventData($EVENT_NAME): $eventId")
}

// OR.

// After initialized, you will be able to use the SDK methods.
EntryPoint.getEventData(
    applicationContext
) { eventData ->
    val eventId = eventData.optLong("eventId", -99)
    Log.d(TAG, "EntryPoint.getEventData(): $eventId")
}
```

### 6. Build your event screen

In this integration, your app is responsible for the screen where the user participates in the event - it is the one you open from your app, and from a tapped notification (step 4). It should:

  * Show the event, with the data obtained in the previous step;
  * Offer a button for the user to join and leave the event, calling `startService` and `stopService`;
  * Show the current state of that button, with `isServiceRunning`;
  * Tell the user what went wrong whenever `startService` returns an error code (see the [Return codes](#return-codes)).

The `startService` method is used to start the Fanmeter service that enables Fanmeter for your client's device during a particular event. This method accepts the eventId obtained in the previous step and should be called as follows (associated, for example, to a particular button). Pass the current `Activity` as context: the SDK uses it to ask the user for any missing location permission and to turn on the GPS. With the application context it cannot ask, and returns -80 or -81 instead.

```kotlin
// e.g. on a button click.
EntryPoint.startService(
    this@MainActivity,
    EVENT_ID,
    null
) {
    Log.d(TAG, "EntryPoint.startService: $it")
}
```

Where:
  * this@MainActivity, is the current activity;
  * EVENT_ID, the id of the event the user will participate when the start service is called;
  * NOTIFICATION_CLASS_RESPONSE, the name of the class that is being instantiated when the user clicks the notification - example: "com.company.activities.SearchActivity" (null opens the app's default view).

The `stopService` method is used to stop the Fanmeter service (can be toggled with the previous method). Even if the user does not explicitly stop the service, it will automatically stop as soon as the event finishes. This returns 1, if success, otherwise an error code.

```kotlin
EntryPoint.stopService(applicationContext) {
    Log.d(TAG, "EntryPoint.stopService: $it")
}
```

Finally, the `isServiceRunning` method is used to check the current status of the Fanmeter service. This returns `isRunning`, true if the service is running, and `eventId`, the id of the event being tracked, which is only set while it is running.

```kotlin
EntryPoint.isServiceRunning(applicationContext) { isRunning, eventId ->
    Log.d(TAG, "EntryPoint.isServiceRunning: $isRunning, $eventId")
}
```

### 7. Listen to the user's participation (optional)

You can subscribe to a listener that will notify you whenever there is a change in the user's participation status. For example, if the user leaves the venue of a geo-restricted event, the listener will alert you to this change. This can be particularly useful for updating the status of banners or buttons within your app.

Two methods are available: `subscribeUserParticipationListener` and `unsubscribeUserParticipationListener`. The first method subscribes the listener to a specific event id, and you can subscribe to multiple events. The second method unsubscribes the listener (if no event id is provided, it will unsubscribe all active listeners) and always returns 1 (Success), as it forces the stop of any or all running listeners.

```kotlin
// Subscribing a listener. The EVENT_ID (a Long) can be obtained with getEventData.
EntryPoint.subscribeUserParticipationListener(
    applicationContext,
    EVENT_ID
) { state ->
    Log.d(TAG, "Event $EVENT_ID | Participation state changed: $state")
}

// OR.

// Unsubscribing a listener. If no event id is set, it cancels all listeners.
EntryPoint.unsubscribeUserParticipationListener {
    Log.d(TAG, "Unsubscribed with result: $it")
}
```

The possible `state` values are listed in the [Participation states](#participation-states).

## Reference

### Methods

| Method | What it does | Returns |
| --- | --- | --- |
| `EntryPoint.initialize` | Initializes the SDK. Required before any other method. | The auth token, or null. |
| `EntryPoint.execute` | Processes a tapped Fanmeter notification. | A `(code, eventId)` pair. |
| `EntryPoint.launchFanmeterNotification` | Launches a local Fanmeter notification, when the app is in the foreground. | A return code. |
| `EntryPoint.getEventData` | Gets an event's data (the closest event, if no title is given). | A `JSONObject`. |
| `EntryPoint.startService` | Starts the Fanmeter service for an event. | A return code. |
| `EntryPoint.stopService` | Stops the Fanmeter service. | 1, if success, otherwise an error code. |
| `EntryPoint.isServiceRunning` | Checks the current status of the Fanmeter service. | An `(isRunning, eventId)` pair. |
| `EntryPoint.subscribeUserParticipationListener` | Notifies every change in the user's participation in an event. | A participation state. |
| `EntryPoint.unsubscribeUserParticipationListener` | Cancels the listener of an event (or all of them). | Always 1. |
| `FanmeterWebInterface` | The Fanmeter bridge to add to the Fanzone's `WebView`. | - |
| `FanmeterWebInterface.loadFanzone` | Loads the Fanzone in your `WebView`, with the auth token. Since version 5.1.0. | Error codes, through `onError`. |
| `FanmeterWebViewClient` | The client the Fanzone's `WebView` must use. | - |
| `FanmeterWebChromeClient` | The chrome client that grants the camera to the Fanzone (FanCashback). | - |

### Return codes

The `execute` and `startService` methods return the following values:
  * 1, success;
  * -80, no GPS/PUSH permissions;
  * -81, GPS disabled;
  * -82, invalid event coordinates;
  * -89, SDK not initialized;
  * -91, invalid notification data (`execute` only);
  * -92, invalid company license;
  * -93, invalid event;
  * -94, event not happening now;
  * -95, invalid external user data;
  * -96, failed to get event data;
  * -97, failed to start the Fanmeter service;
  * -98, another Fanmeter service is already running.

The `onError` callback of `FanmeterWebInterface.loadFanzone` returns the following values:
  * -89, SDK not initialized;
  * -90, invalid Fanzone URL;
  * -96, failed to get the auth token (e.g. no network or a timeout).

### Participation states

The `subscribeUserParticipationListener` listener can return the following status codes:
  * 0: User is not participating;
  * 1: Validating the user participation (validation may take up to 30 seconds);
  * 2: User is participating;
  * 3: User has GPS disabled;
  * 4: User is out of venue;
  * 5: Unknown GPS coordinates.

For more info visit [our website](https://pluggableai.xyz/) or give us feedback to <info@pluggableai.xyz>.
