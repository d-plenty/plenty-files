# screens: success

- commit: f4b19e109069d23053d79ef8a66081a7b1d6de16
- ref: main
- run: https://github.com/d-plenty/plenty-files/actions/runs/47111256637
- time: 2026-12-03T13:31:04Z

## Errors
```
```
## End of the log
```
> Task :app:mapFossDebugSourceSetPaths
> Task :app:compileFossDebugNavigationResources
> Task :app:createFossDebugCompatibleScreenManifests
> Task :app:extractDeepLinksFossDebug

> Task :app:processFossDebugMainManifest
/home/runner/work/plenty-files/plenty-files/app/src/main/AndroidManifest.xml Warning:
	uses-permission#com.samsung.android.providers.context.permission.WRITE_USE_APP_FEATURE_SURVEY was tagged at AndroidManifest.xml:0 to remove other declarations but no other declaration present

> Task :app:processFossDebugManifest
> Task :app:mergeFossDebugJniLibFolders
> Task :app:processFossDebugManifestForPackage
> Task :app:mergeFossDebugNativeLibs

> Task :app:stripFossDebugDebugSymbols
Unable to strip the following libraries, packaging them as they are: libandroidx.graphics.path.so, libimage_processing_util_jni.so, libsurface_util_jni.so. Run with --info option to learn more.

> Task :app:processFossDebugResources
> Task :plenty-apps:commons:compileDebugJavaWithJavac
> Task :plenty-apps:commons:compressDebugJavaRes
> Task :plenty-apps:commons:bundleLibCompileToJarDebug
> Task :app:validateSigningFossDebug
> Task :plenty-apps:commons:bundleLibRuntimeToDirDebug
> Task :app:writeFossDebugAppMetadata
> Task :app:writeFossDebugSigningConfigVersions
> Task :app:mergeLibDexFossDebug
> Task :app:compileFossDebugKotlin
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/activities/MimeTypesActivity.kt:249:24 'static fun setOnActionExpandListener(p0: MenuItem!, p1: MenuItemCompat.OnActionExpandListener!): MenuItem!' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/activities/MimeTypesActivity.kt:249:90 'interface OnActionExpandListener : Any' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/activities/ReadTextActivity.kt:72:46 'fun get(p0: String!): Any?' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/activities/SaveAsActivity.kt:52:49 'fun <T : Parcelable!> getParcelableExtra(p0: String!): T?' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/activities/SimpleActivity.kt:64:17 'fun startActivityForResult(p0: Intent, p1: Int): Unit' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/activities/SimpleActivity.kt:67:21 'fun startActivityForResult(p0: Intent, p1: Int): Unit' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/adapters/DecompressItemsAdapter.kt:81:21 Condition is always 'true'.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/adapters/DecompressItemsAdapter.kt:136:34 'fun getDrawable(p0: Int): Drawable!' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/adapters/ItemsAdapter.kt:378:38 'fun getDrawable(p0: Int): Drawable!' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/adapters/ItemsAdapter.kt:420:22 'fun into(p0: Int, p1: Int): FutureTarget<Drawable!>!' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/adapters/ItemsAdapter.kt:885:42 Only safe (?.) or non-null asserted (!!.) calls are allowed on a nullable receiver of type 'Array<(out) File!>?'.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/adapters/ItemsAdapter.kt:983:11 Unchecked cast of 'List<ListItem>' to 'ArrayList<FileDirItem>'.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/adapters/ItemsAdapter.kt:990:42 Unchecked cast of 'Any' to 'ArrayList<ListItem>'.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/adapters/ItemsAdapter.kt:1163:34 'fun getDrawable(p0: Int): Drawable!' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/fragments/RecentsFragment.kt:166:29 'fun bundleOf(vararg pairs: Pair<String, Any?>): Bundle' is deprecated. This method does not provide type safety at compile time. Use the platform `Bundle` class directly instead.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/fragments/StorageFragment.kt:152:42 'fun getColor(p0: Int): Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/fragments/StorageFragment.kt:153:44 'fun getColor(p0: Int): Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/fragments/StorageFragment.kt:154:48 'fun getColor(p0: Int): Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/fragments/StorageFragment.kt:155:45 'fun getColor(p0: Int): Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/fragments/StorageFragment.kt:156:43 'fun getColor(p0: Int): Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/fragments/StorageFragment.kt:157:43 'fun getColor(p0: Int): Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/fragments/StorageFragment.kt:442:29 'fun bundleOf(vararg pairs: Pair<String, Any?>): Bundle' is deprecated. This method does not provide type safety at compile time. Use the platform `Bundle` class directly instead.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/pdf/PdfFormDialog.kt:51:39 Cast is redundant.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/scan/ScanActivity.kt:240:16 'var statusBarColor: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/scan/ScanActivity.kt:241:16 'var navigationBarColor: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/share/SendActivity.kt:65:16 'fun <T : Parcelable!> getParcelableArrayListExtra(p0: String!): ArrayList<T!>?' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/share/SendActivity.kt:66:58 'fun <T : Parcelable!> getParcelableExtra(p0: String!): T?' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-files/plenty-files/app/src/main/kotlin/family/plenty/files/share/SendActivity.kt:67:66 'fun <T : Parcelable!> getParcelableArrayListExtra(p0: String!): ArrayList<T!>?' is deprecated. Deprecated in Java.

> Task :app:compileFossDebugJavaWithJavac
> Task :app:compressFossDebugJavaRes
> Task :app:mergeFossDebugJavaResource
> Task :app:dexBuilderFossDebug
> Task :app:mergeProjectDexFossDebug
> Task :app:packageFossDebug
> Task :app:createFossDebugApkListingFileRedirect
> Task :app:assembleFossDebug
gradle/actions: Writing build results to /home/runner/work/_temp/.gradle-actions/build-results/__run-1796303041427.json

[Incubating] Problems report is available at: file:///home/runner/work/plenty-files/plenty-files/build/reports/problems/problems-report.html

Deprecated Gradle features were used in this build, making it incompatible with Gradle 10.

You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.

For more on this, please refer to https://docs.gradle.org/9.8.2/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.

BUILD SUCCESSFUL in 4m 40s
62 actionable tasks: 62 executed
Consider enabling configuration cache to speed up this build: https://docs.gradle.org/9.8.2/userguide/configuration_cache_enabling.html

## light

- light: tab Clean, tab 1 of 4: opened See storage map
- light: tab Browse, tab 2 of 4: opened See storage map
- light: tab Scan, tab 3 of 4: opened See storage map
- light: tab Share, tab 4 of 4: opened See storage map
- Settings > Accounts and clouds: opened a new screen or dialog
- Settings > Browsing: opened a new screen or dialog

## dark

- dark: tab Clean, tab 1 of 4: opened See storage map
- dark: tab Browse, tab 2 of 4: opened See storage map
- dark: tab Scan, tab 3 of 4: opened See storage map
- dark: tab Share, tab 4 of 4: opened See storage map
- Settings > Accounts and clouds: opened a new screen or dialog
- Settings > Browsing: opened a new screen or dialog
- Settings > Clean-up: opened a new screen or dialog
- Settings > Scanner: opened a new screen or dialog
- Settings > Sharing, sdk_gphone64_x86_64: opened a new screen or dialog
- Settings > Safe folder: opened a new screen or dialog
- Settings > Coming soon: opened a new screen or dialog
- Settings > Google Drive, OneDrive and Dropbox sign-in, Soon: opened a new screen or dialog
- Settings > About Google Drive, OneDrive and Dropbox sign-in: opened a new screen or dialog
- Settings > Proton Drive, Soon: opened a new screen or dialog
- Settings > About Proton Drive: opened a new screen or dialog
- Settings > Send through Plenty Connect, Soon: opened a new screen or dialog
- Settings > About Send through Plenty Connect: opened a new screen or dialog
- Settings > Folder sync, Soon: opened a new screen or dialog
- Settings > About Folder sync: opened a new screen or dialog
- Settings > Encrypted cloud folders, Soon: opened a new screen or dialog
- Settings > About Encrypted cloud folders: opened a new screen or dialog
- Settings > Searchable text, Soon: opened a new screen or dialog
- Settings > About Searchable text: opened a new screen or dialog
- Settings > Wi-Fi file server, Soon: opened a new screen or dialog
- Settings > About Wi-Fi file server: opened a new screen or dialog
- Settings > Send to Plenty apps, Soon: opened a new screen or dialog
- Settings > About Send to Plenty apps: opened a new screen or dialog

## The icon on the home screen

0 problems
```
