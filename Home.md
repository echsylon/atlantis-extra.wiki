#### Introduce it to your app
Atlantis Extra is an integration layer between your app and Atlantis. You simply another Gradle dependency to your project and you're ready to go:

```groovy
mockCompile 'com.echsylon.atlantis:atlantis:2.3.1'
mockCompile 'com.echsylon.atlantis:atlantis-extra:0.2.1'
```

Note that the above example would add the dependency for a `mock` build type (which you, of course, need to define yourself in your gradle build script). Also note that Atlantis-Extra expects you to provide the Atlantis dependency as well in your app.

Keep in mind, though, that [Atlantis still only listens to `localhost:8080`](https://github.com/echsylon/atlantis/wiki)

#### Two more layers of control
What Atlantis Extra really brings to the party is two more ways of controlling the mock environment. These layers (1) allows the *user* to start and stop the environment at will, and (2) ensures a - seen from your apps perspective - external runtime keeping Atlantis alive for you.

Both the `Activity` and the `Service` is already defined in the `atlantis-extra` library and will be merged into your apps `AndroidManifest` by the Android build system.

The user interface is exposed as an additional `Activity`, available in the Android App Launcher. While the service is running (not the same as Atlantis being started) there is also a status bar notification, which, when clicked on, will launch the Atlantis settings activity in a new task. Would you still want to link to the `Activity` from within your app, without introducing a compile time dependency, you could do it like so:

```java
    startActivity(new Intent(Intent.ACTION_VIEW,
            Uri.parse("content://atlantis.echsylon.com")));
```

Would you, furthermore, find yourself in the very remote scenario of having to manipulate the Atlantis Service programmatically from your app code, you could do it like below. Starting and stopping the service would be done by:

```java
    ComponentName component = new ComponentName(
            "{INSERT_YOUR_APP_PACKAGE_HERE}",
            "com.echsylon.atlantis.extra.AtlantisService");

    Intent intent = new Intent("echsylon.atlantis.action.SET");
    intent.setComponent(component);
    intent.putExtra("echsylon.atlantis.extra.FEATURE", "ATLANTIS");
    intent.putExtra("echsylon.atlantis.extra.ENABLE", true); // false = stop
    intent.putExtra("echsylon.atlantis.extra.DATA", "asset://config.json");

    if (startService(intent) == null)
        Log.d("TAG", "Atlantis isn't available in this build config");
```

And you can enable/disable recording of missing requests like so:

```java
    ComponentName component = new ComponentName(
            "{INSERT_YOUR_APP_PACKAGE_HERE}",
            "com.echsylon.atlantis.extra.AtlantisService");

    Intent intent = new Intent("echsylon.atlantis.action.SET");
    intent.setComponent(component);
    intent.putExtra("echsylon.atlantis.extra.FEATURE", "RECORD");
    intent.putExtra("echsylon.atlantis.extra.ENABLE", true); // false = disable

    if (startService(intent) == null)
        Log.d("TAG", "Atlantis isn't available in this build config");
```

Having a look at the `AtlantisSettingsFragment` you can also learn how to bind to the service and use the API a bit more direct.

#### Branding it with your colors

The user facing `Activity` will enable means of controlling Atlantis, it will however not honor your apps theme by default. To have it look a bit more like your app and maybe even give it a more suitable label you can do the following addition to your `AndroidManifest.xml`:

```xml
    <!-- This is only to contaminate the Atlantis Settings activity with
         a custom app theme and set a parent activity to it. -->
    <activity
        android:name="com.echsylon.atlantis.extra.AtlantisSettingsActivity"
        android:label="Mock Settings"
        android:theme="@style/MyAppTheme"
        tools:replace="android:label,android:theme"/>
```

Keep in mind that the `AtlantisSettingsActivity` is extending the platform `PreferenceActivity` class (i.e. *not* the `AppCompatActivity`) and that it has the default platform behavior when it comes to `ActionBar` (i.e. not the `Toolbar` approach).