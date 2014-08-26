Piwik Android SDK.md

Tracking Android apps using the Piwik Tracking SDK for Android

This document describes how to get started using the Piwik Tracking SDK for Android. Piwik is the leading open source web analytics platform that gives you valuable insights into your website's visitors, your marketing campaigns and much more, so you can optimize your strategy and experience of your visitors.

# What are the benefits?

Using Piwik to track your app usage gives interesting statistics such as:

* number of active users (per day, week, month, …) of my mobile or desktop app,

* how long users spend in the app,

* track which icons, buttons are clicked (or any other custom event),

* record device info, operating system,

* reports on any Custom Variables you that are relevant to your app (see examples below),

* how often is the app opened? When and how long is the app opened?

* number of new users, active users, total users,

* record errors or exception thrown

# Integrating Piwik into your Android app

## 1. Updating AndroidManifest.xml 

Update your AndroidManifest.xml file by adding the following permissions:

 

`<uses-permission `

`    android:name="android.permission.INTERNET" />`

`<uses-permission `

`    android:name="android.permission.ACCESS_NETWORK_STATE" />`

Those permissions are needed to send tracking data to your Piwik instance over the Internet.

## 2. Initializing Tracker

To ensure that the metrics are not over-counted, it is highly recommended that the tracker be created and managed in the `Application` class. You can do so by adding a method like this:

`Tracker piwikTracker;`

`synchronizedTracker getTracker(){`

`    if (piwikTracker) {`

`        return piwikTracker;`

`    }`

`    Piwik analytics = Piwik.getInstance(this);`

`    piwikTracker = (analytics.newTracker(piwikServerUrl, idsite);`

`    return piwikTracker;`

`}`

Make sure to replace the String `piwikServerUrl` with your actual Piwik URL such as  '[https://piwik.example.org](https://piwik.example.org)' and `idsite` with an Integer of the actual Piwik site id you are tracking visits and actions for. Now this tracker can be used for sending data to Piwik.

### Sessions

A session represents a single period of user interaction with your app. By default, Piwik will group hits that are received within 30 minutes of one another into the same session. You can configure Piwik to automatically start new sessions when users have placed your app in the background for a period of time. This session timeout period is defined by the `setSessionTimeout` method.

`tracker.setSessionTimeout(30 * 60);`

You can manually start a new session when sending a hit to Piwik by using the `setNewSession` method.

`tracker.setNewSession();`

## 3. Accessing the tracker instance

Within your application you can get an instance of the tracker for example as follows:

`SampleApp app   = getActivity().getApplication();`

`Tracker tracker = app.getTracker();`

## 4. Adding tracker methods

These class methods are basic ones that will track your activity start and stop events. Add this code to your Activity's or Fragment’s `onStart `or` onResume` method:

`tracker.activityStart(this);`

and this method to `onStop`:

`tracker.activityStop(this);`

A screen view will be automatically tracked and it won’t be needed to call `trackScreenView` manually.

## 5. Tracking app downloads

To track the number of app downloads you may call the method `trackNewAppDownload`. Make sure to call this method only once per user. For instance by using `SharedPreferences`:

`SharedPreferences prefs = PreferenceManager.getDefaultSharedPreferences(this);`

`if(!prefs.getBoolean('firstTime', false)) {`

`    tracker.trackNewAppDownload();`

`    SharedPreferences.Editor editor = prefs.edit();`

`    editor.putBoolean('firstTime', true);`

`    editor.commit();`

`}`

Alternatively you can use the convenience method `trackAppDownload()`. which does basically exactly this.

## 6. Tracking screen views

During a valid tracking session, you can track screen views by supplying the name of the Activity or screen using the `trackScreenView` method. This method takes a simple developer-defined String value and logs a "view" to Piwik. You'll want to ensure that you define unique names for each item you want to track using this method. Use slashes to set one or several categories for this action.

`// Where path is a String representing the screen name such `

`// as '/category/screenname'.`

`tracker.trackScreenView(path);`

Optionally, you can set a screen title before tracking the screen view by calling the `setScreenTitle` method. By default, Piwik uses the URL of the current page as the page title in the Piwik interface. If your URLs are not simple, or if you prefer a human readable way Piwik tracks your pages, you can specify the page title in addition. A common use is to set the label of the current activity:

`tracker.setScreenTitle('Signup'); `

`tracker.trackScreenView('/user/signup');`

If you make use of the screen title make sure to set it before each `trackScreenView` call as it will not be resetted afterwards.

## 7. Tracking user events

Events are a useful way to collect data about a user's interaction with interactive components of your app, like button presses or the use of a particular item in a game.

The `trackEvent` method takes four parameters:

* A category (required) – this String defines the event category. You might define event categories based on the class of user actions, like clicks or gestures or voice commands, or you might define them based upon the features available in your application (play, pause, fast forward, etc.).

* An action (required) – this String defines the specific event action within the category specified. In the example, we are basically saying that the category of the event is user clicks, and the action is a button click.

* A label (optional) – this String defines a label associated with the event. For example, if you have multiple Button controls on a screen, you might use the label to specify the specific View control identifier that was clicked.

* A value (optional) – this Integer defines a numeric value associated with the event. For example, if you were tracking "Buy" button clicks, you might log the number of items being purchased, or their total cost.

`tracker.trackEvent('Clicks', 'Button', 'Easy', 0);`

`tracker.trackEvent('Completions', 'Game-Deaths', 'Level-One', 15);`

## 8. Tracking Goals

By default, Goals in Piwik are defined as "matching" parts of the screen path or screen title. In this case a conversion is logged automatically. In some situations, you may want to trigger a conversion manually on other types of actions, for example:

* when a user submits a form

* when a user has stayed more than a given amount of time on the page

* when a user does some interaction in your Android application

To trigger a goal manually you can simply call the method `trackGoal`:

`// Where path is an Integer representing the id of a goal such as 1.`

`tracker.trackGoal(idGoal);`

## 9. Tracking Exceptions

Caught exceptions are errors in your app for which you've defined exception handling code, such as the occasional timeout of a network connection during a request for data. Measure a caught exception by setting the exception field values on the tracker and sending the hit, as in this example:

`// Where description is a String and isFatal a boolean`

`tracker.trackException(description, isFatal);`

Uncaught exceptions can be sent to Piwik automatically.

`// Enabled by default`

`tracker.reportUncaughtExceptions(false);`

## 10. Setting Custom Variables

A custom variable is a custom name-value pair that you can assign to your users or screen views, and then visualize the reports of how many visits, conversions, etc. for each custom variable. A custom variable is defined by a name — for example, "User status" — and a value – for example, "LoggedIn" or "Anonymous". You can track up to 5 custom variables for each user to your app, and up to 5 custom variables for each screen view. 

Custom variables are assigned by calling `setUserCustomVariable` for user scope and `setScreenCustomVariable` for screen scope. Those methods have to be called before a call to `trackScreenView` and take 3 arguments:

* An index (required) – this Integer accepts values from 1 to 5. A given custom variable name must always be stored in the same "index" per session. For example, if you choose to store the variable name = "Gender" in index = 1 and you record another custom variable in index = 1, then the "Gender" variable will be deleted and replaced with the new custom variable stored in index 1.

* A name (required) – this String defines the name of a specific Custom Variable such as "User type". 

* A value (required) – this String defines the value of a specific Custom Variable such as "Customer". Custom variable names and values are limited to 200 characters in length each.

Custom variables of scope "user" are only valid for the current session. When the same user returns to your app, the custom variables will be empty. If you want to persist a custom variable to a user, for example "UserType = Customer", you must call the function `setUserCustomVariable` at least once during each session.

`tracker.setUserCustomVariable(1, 'User type', 'Customer');`

`tracker.setUserCustomVariable(2, 'Age', '99');`

`tracker.setScreenCustomVariable(1, 'EAN', '1234567890123');`

`tracker.setScreenCustomVariable(2, 'Price', '0.99');`

## 11. Setting a user id

To track a user accurately and to track the same users across multiple apps you only need to set the User ID on a tracker once. By setting it on the tracker, the ID will be sent with all subsequent hits. Typically, the user ID can be a hash of the user email (if user is logged in), or the hash of the user username. 

`tracker.setUserId(user.getId());`

## 12. Setting additional API parameters

​You can set any additional [Tracking API Parameters](http://developer.piwik.org/api-reference/tracking-api) within the SDK. This includes for example the local time (parameters h, m and s).

`tracker.set('h', '10');`

`tracker.set('m', '45');`

`tracker.set('s', '30');`

## 13. Tracking device and app settings

The Piwik SDK will try to automatically detect the app name, app version, Android version, device model, screen resolution, language, and more if not specifically provided using methods such as `setScreenResolution` or `setAppName`.

## 14. Dispatching

Data collected using the Piwik SDK for Android is stored locally before being dispatched on a separate thread to Piwik. By default, pending data is dispatched every 120 seconds. Set the interval to 0 to dispatch events as soon as they are queued. If a negative value is used the dispatch timer will never run, a manual dispatch must be used.

 

`tracker.setDispatchInterval(-1);`

`tracker.dispatch();`

## 15. App-level Opt Out

You can enable an app-level opt out flag that will disable Piwik across the entire app. Note that this flag must be set each time the app starts up and will default to false. To set the app-level opt out, use:

`Piwik.getInstance(this).setAppOptOut(true); `

In a typical implementation, an app might listen for a change in `SharedPreferences`, and update the Piwik opt out setting accordingly.

## 16. Dry Run

The SDK provides a dryRun flag that when set, prevents any data from being sent to Piwik. The dryRun flag should be set whenever you are testing or debugging an implementation and do not want test data to appear in your Piwik reports. To set the dry run flag, use:

`Piwik.getInstance(this).setDryRun(true);`

