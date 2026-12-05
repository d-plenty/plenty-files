# screens: cancelled

- commit: b267ad51d045fa4b9879187ab5b2b93cc2301612
- ref: main
- run: https://github.com/plentysoftware/plenty-files/actions/runs/47533523602
- time: 2026-12-05T15:20:41Z

## Errors
```
```
## End of the log
```
To honour the JVM settings for this build a single-use Daemon process will be forked. For more on this, please refer to https://docs.gradle.org/9.8.2/userguide/gradle_daemon.html#sec:disabling_the_daemon in the Gradle documentation.
Daemon will be stopped at the end of the build 
Type-safe project accessors is an incubating feature.

> Configure project :app
WARNING: The option setting 'android.enableJetifier=true' is deprecated.
The current default is 'false'.
It will be removed in version 10.0 of the Android Gradle plugin.
Add android.sync.suppressAgpWarnings=UNSUPPORTED_PROJECT_OPTION_USE to the gradle.properties file to suppress this warning.

> Configure project :plenty-apps:commons
WARNING: The option setting 'android.enableJetifier=true' is deprecated.
The current default is 'false'.
It will be removed in version 10.0 of the Android Gradle plugin.
Add android.sync.suppressAgpWarnings=UNSUPPORTED_PROJECT_OPTION_USE to the gradle.properties file to suppress this warning.

> Task :plenty-apps:commons:preBuild UP-TO-DATE
> Task :app:preBuild UP-TO-DATE
> Task :plenty-apps:commons:preDebugBuild UP-TO-DATE
> Task :app:preFossDebugBuild UP-TO-DATE
> Task :app:mergeFossDebugNativeDebugMetadata NO-SOURCE
> Task :plenty-apps:commons:generateDebugResources

> Task :app:dataBindingMergeDependencyArtifactsFossDebug
WARNING: [Processor] Library '/home/runner/.gradle/caches/modules-2/files-2.1/androidx.media3/media3-ui/1.5.1/d3c8f8eee6b0ceb7a55c75e3c2c63948948f69d9/media3-ui-1.5.1.aar' contains references to both AndroidX and old support library. This seems like the library is partially migrated. Jetifier will try to rewrite the library anyway.
 Example of androidX reference: 'androidx/media3/ui/PlayerNotificationManager'
 Example of support library reference: 'android/support/v4/media/session/MediaSessionCompat$Token'

> Task :plenty-apps:commons:packageDebugResources
> Task :plenty-apps:commons:processDebugNavigationResources
> Task :plenty-apps:commons:dataBindingMergeDependencyArtifactsDebug
> Task :plenty-apps:commons:generateDebugAssets UP-TO-DATE
> Task :plenty-apps:commons:javaPreCompileDebug
> Task :plenty-apps:commons:mergeDebugAssets
> Task :plenty-apps:commons:writeDebugAarMetadata
> Task :plenty-apps:commons:extractDeepLinksDebug
> Task :plenty-apps:commons:mapDebugSourceSetPaths
> Task :plenty-apps:commons:mergeDebugJniLibFolders
> Task :plenty-apps:commons:mergeDebugNativeLibs NO-SOURCE
> Task :plenty-apps:commons:copyDebugJniLibsProjectOnly
> Task :plenty-apps:commons:parseDebugLocalResources

> Task :plenty-apps:commons:processDebugManifest
/home/runner/work/plenty-files/plenty-files/plenty-apps/commons/src/main/AndroidManifest.xml:49:5-51:31 Warning:
	uses-permission#android.permission.USE_BIOMETRIC was tagged at AndroidManifest.xml:49 to remove other declarations but no other declaration present
/home/runner/work/plenty-files/plenty-files/plenty-apps/commons/src/main/AndroidManifest.xml:53:5-55:31 Warning:
	uses-permission#${applicationId}.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION was tagged at AndroidManifest.xml:53 to remove other declarations but no other declaration present
/home/runner/work/plenty-files/plenty-files/plenty-apps/commons/src/main/AndroidManifest.xml:58:5-60:31 Warning:
	uses-permission#com.samsung.android.providers.context.permission.WRITE_USE_APP_FEATURE_SURVEY was tagged at AndroidManifest.xml:58 to remove other declarations but no other declaration present
/home/runner/work/plenty-files/plenty-files/plenty-apps/commons/src/main/AndroidManifest.xml:87:9-90:57 Warning:
	activity#com.journeyapps.barcodescanner.CaptureActivity@android:screenOrientation was tagged at AndroidManifest.xml:87 to replace other declarations but no other declaration present

> Task :plenty-apps:commons:compileDebugLibraryResources
> Task :app:generateFossDebugResources
> Task :plenty-apps:commons:dataBindingGenBaseClassesDebug
> Task :plenty-apps:commons:generateDebugRFile
> Task :app:generateFossDebugBuildConfig
> Task :app:packageFossDebugResources
> Task :app:processFossDebugNavigationResources
> Task :app:parseFossDebugLocalResources
> Task :app:mergeFossDebugResources
> Task :app:javaPreCompileFossDebug
> Task :app:generateFossDebugRFile
> Task :app:dataBindingGenBaseClassesFossDebug
> Task :app:generateFossDebugAssets UP-TO-DATE
> Task :app:mergeFossDebugAssets
> Task :app:compressFossDebugAssets
> Task :app:generateFossDebugGlobalSynthetics
> Task :app:desugarFossDebugFileDependencies
> Task :app:checkFossDebugDuplicateClasses
> Task :app:checkFossDebugAarMetadata
> Task :plenty-apps:commons:kspDebugKotlin
> Task :app:mergeExtDexFossDebug
> Task :plenty-apps:commons:compileDebugKotlin
```
