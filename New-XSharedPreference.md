## New XSharedPreference

Since EdXposed API 93, a new `XSharedPreference` is provided targeted for modules with sdk > 27. Modules developers can enable this new `XSharedPreference` support by modifying the metadata of your modules to set `xposedminversion` to 93 or above, or add `xposedsharedprefs`.


### For the moulde
When enabled, EdXposed will automatically hook `ContextImpl.getPreferencesDir()` so that your `Context.getSharedPreference` and `PreferenceFragment` could work without further modification. Also, EdXposed hooks `ContextImpl.checkMode(int)` so that you can easily get a world readable shared preference by passing `Context.MODE_WORLD_READABLE` to `Context.getSharedPrefence`.

If you are using `xposedsharedprefs` to indicate your module will use this new feature, you probably want to ensure this feature is working properly. The following kotlin code snippet will do the magic:

```kotlin
val pref = try {
    context.getSharedPreference(MY_PREF_NAME, Context.MODE_WORLD_READABLE)
} catch (e: SecurityException) {
    // The new XSharedPreference is not enabled or module's not loading
    null // other fallback, if any
}
```

Notice that EdXposed will help you to make the preference world readable if and only if you are getting preference in mode `Context.MODE_WORLD_READABLE`.

### For the hooked app

To read the preference from the hooked app, you can simply use `	XSharedPreferences(String packageName)` or `XSharedPreferences(String packageName, String prefFileName)` to retrieve the preference. Notice that you cannot use the `XSharedPreferences(File prefFile)` because the preference file is stored in a random directory.

You should check the permission before you read anything from the module. You should also load the preference if you need it. Try to split the preference file to multiple files for different purposes. Here's an example:

```kotlin
class XposedInit : IXposedHookLoadPackage, IXposedHookZygoteInit, IXposedHookInitPackageResources {

    companion object {
        fun getPref(path: String) : SharedPreference? {
            val pref = XSharedPreference(BuildConfig.APPLICATION_ID, path)
            return if(pref.file.canRead()) pref else null
        }

        // lazy loads when needed
        val prefForZygote by lazy { getPref("zygote_conf") }

        // lazy loads when needed
        val prefForA by lazy { getPref("a_conf") }

        // lazy loads when needed
        val prefForB by lazy { getPref("b_conf") }
    }

    override fun initZygote(startupParam: StartupParam) {
        prefForZygote?.let {
            // do things with it
        } ?: Log.e(TAG, "Cannot load pref for zygote properly")
    }


    override fun handleLoadPackage(lpparam: LoadPackageParam) {
        when(lpparam.packageName) {
            PACKAGE_NAME_A -> {
                prefForA?.let {
                    // do things with it for A
                } ?: Log.e(TAG, "Cannot load pref for A properly")
            }

            PACKAGE_NAME_B -> {
                prefForB?.let {
                    // do things with it for B
                } ?: Log.e(TAG, "Cannot load pref for B properly")

            }

            BuildConfig.APPLICATION_ID -> {
                // hook myself
            }

            default -> {
                // skip
            }
        }
    }

    override fun handleInitPackageResources(resparam: XC_InitPackageResources.InitPackageResourcesParam) {
        // simliar to handleLoadPackage
    }
}


```