#### Introduce it to your app
Atlantis Extra is an integration layer between your app and Atlantis. It ensures a runtime Atlantis can live in and it offers some basic UI to control Atlantis. You simply add a Gradle dependency to your project and you're basically ready to go:

```groovy
debugCompile 'com.echsylon.atlantis:atlantis-extra:0.0.2'
```

Keep in mind, though, that you still somehow need to change your base URL for the build type you compile Atlantis with (`debug` in above example). Atlantis will only listen on `http://localhost:8080`.

#### Branding it with your colors

By adding the above dependency you will get an extra launcher `Activity` for your `debug` build type app. The `Activity` will enable means of controlling Atlantis, it will however not honor your apps theme by default. To have it look a bit more like your app and maybe even give it a more suitable label you can do the following addition to your `AndroidManifest.xml`:

```xml
        <!-- This is only to contaminate the Atlantis Settings activity with
             a custom app theme and set a parent activity to it. -->
        <activity
            android:name="com.echsylon.atlantis.extra.AtlantisSettingsActivity"
            android:label="Mock Settings"
            android:parentActivityName=".MainActivity"
            android:theme="@style/MyAppTheme"
            tools:replace="android:label,android:theme"/>
```

Keep in mind that the `AtlantisSettingsActivity` is extending the platform `PreferenceActivity` class (i.e. *not* the `AppCompatActivity`) and that it has the default platform behavior when it comes to `ActionBar` (i.e. not the `Toolbar` approach). The latter will directly constrain what `theme` you apply to the activity. You should refrain from incarnations of `Theme.AppCompat.Light.NoActionBar` and alike, as they would directly disable the `ActionBar`.