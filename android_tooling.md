## Getting started with Android

## TOC
* [Scaloid](#scaloid)
  * [Notes on Scaloid install](#scaloid_install)
* [IDE & Build Tool](#ide)
* [Android Tooling](#tooling)

<a name="scaloid">
### Scaloid

It seems like the best platform to build object-functional programs on Android is Scaloid. Here are some reference materials about Scaloid:

* docs
  * [project homepage](https://github.com/pocorall/scaloid/)
  * [full api](http://docs.scaloid.org/common/latest/#org.scaloid.common.package)
  * [blog](http://blog.scaloid.org/)

* example projects
  * [hello world example using sbt](https://github.com/pocorall/hello-scaloid-sbt)
  * [hello world using gradle](https://github.com/pocorall/hello-scaloid-gradle)
  * [collection of demo projects](https://github.com/pocorall/scaloid-apidemos)

<a name="scaloid_install">
### notes on scaloid install

#### command given on github to update android SDK is incomplete
  * needs target
  * run `android list targets` first
  * choose an id (one corresponding to API v 21) -- for me it's 1
  * run `android update project -p . -t 1` (or replace 1 with id like `android-21`

#### steps to edit Run/Debug config don't happen automatically
* to do it manually:
  * select `Run/Edit Configuration` from Menu
  * select `Android Application` from lefthand pane
  * look for tab that says `before Launch`
    * delete `run Make`
    * click plus button
    * select `SBT` from dropdown
    * paste `android:package-debug` into text field

#### config and compile errors:
* on Project Import, following dependency warnings were triggered:
```
[warn] There may be incompatibilities among your library dependencies.
[warn] Here are some of the libraries that were evicted:
[warn] 	* net.sf.proguard:proguard-base:4.11 -> 5.0
[warn] Run 'evicted' to see detailed eviction warnings
```
* compiling fails with errors:
  * first:
  ```
  Error:scalac: error while loading Object, Missing dependency 'object scala in compiler mirror', required by /Users/aguestuser/Library/Android/sdk/platforms/android-21/android.jar(java/lang/Object.class)
  ```
  * second:
  ```
  Error:scalac: Error: object scala in compiler mirror not found.
  scala.reflect.internal.MissingRequirementError: object scala in compiler mirror not found.
  at scala.reflect.internal.MissingRequirementError$.signal(MissingRequirementError.scala:17)
  ```

* guides & tutorials
  * scalon id-specific
    * [jpres38 tutorial](https://github.com/JPrez38/Scala-Android-Tutorial)
    * [gaston hillar tutorial -- part 1](http://www.drdobbs.com/mobile/developing-android-apps-with-scala-and-s/240161584
    )
    * [gaston hillar tutorial -- part 2](http://www.drdobbs.com/mobile/developing-android-apps-with-scala-and-s/240162204)
  * scala & android in general (good tooling walk-through):
    * [cake solutions tutorial](http://www.cakesolutions.net/teamblogs/scala-and-android)
    * NOTE: not specifically about scaloid: about scala on android in general

<a name="ide">
### IDE & Build tool

At the moment, it's sort of a toss-up between:

1. Android Studio as the IDE with Gradle as the build tool
  * _pros:_
    * this is by far the most common platform for Android developers. Googling our problems will be easier.
    * it just got revamped and is _extremely_ well documented by Google
    * Android Studio is built on top of InteliJ, so we can still get most of the cool features we would have gotten from it, plus possibly more cool features (ie: tightly integrate running and testing on emulators or devices) that might not be available on vanilla InteliJ
  * _cons_:
    * it enforces use of gradle as the build tool, but sbt seems to be the most common build tool used on Scala projects
    * it seems intended for use with Java, not Scala

2. InteliJ as the IDE with sbt as the build tool
   * _pros_:
     * allows use of sbt, which seems like the more common build tool for Scala developers
     * might have more robust features for supporting Scala development
   * _cons_:
     * is (perhaps?)not as widely in use by Android developers
     * is not officially supported or documented by Google (unlike Android Studio)
     * using sbt might put us at odds with other Googlable examples of what we're trying to do

Some resources to help make the decision:

* [Android Studio homepage](http://developer.android.com/tools/studio/index.html)
* [Gradle homepage](https://www.gradle.org/)
* [InteliJ homepage](https://www.jetbrains.com/idea/)
* [SBT homepage](http://www.scala-sbt.org/documentation.html)
* [FAQ on InteliJ's Android Studio plugin](http://blog.jetbrains.com/idea/2013/05/intellij-idea-and-android-studio-faq/)
* [InteliJ's Android Studio Plugin](http://plugins.jetbrains.com/plugin/?id=1347)

<a name="tooling">
### Android Tooling

This can be a pain, and I have still not succeeded at getting an emulator up and running. Below are the steps I took to get the design environment set up. Your mileage may vary.

A couple decent walkthroughs of setting up the design environment:
* [from cakewalk](http://www.cakesolutions.net/teamblogs/scala-and-android)
* [from google](http://developer.android.com/tools/workflow/index.html)

#### JDK
* make sure you have JDK 7
  * [download link](http://www.oracle.com/technetwork/java/javase/tech/index-jsp-138795.html)


#### Android Suite
* download from ___ and follow instructions
* will automatically install Android SDK and launch Android SDK Manager


#### Android SDK
* can be installed as stand-alone (i didn't do this)
  * brew version is out-of-date?

* from Android Suite install:
  * default install location:
  `~/Library/Android/skd`

* after install, set path files in `~/.bashrc` as follows:

  ```
  export ANDROID_HOME="/Users/aguest/Library/Android/sdk"
  export PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
  ```
* launch Android SDK Manager
  * launched automatically after install?
  * from welcome dialogue, click "Configure"
  * or from CL: `android sdk` (after setting path)

#### AVD (Android Virtual Device)

* config:
  * choose device, target OS, chipset, memory allocation
  * be sure to allocate enough memory in HAXM to run it!

* launch
  * from CL: `android avd`
  * from Android Suite: ??

#### HAXM (Hardware Accelarated Execution Manager)

* necessary to make yr emulator not run at snail's pace
* default install doesn't seem to work

* Default Install (doesn't work!):
  * is an option in Android SDK Manager
  * dmg located at: `~/Library/Android/sdk/extras/intel/Hardware_Accelerated_Execution_Manager/`
  * default RAM allocation is 1024, often not enough for emulators
  * to re-install nav to dmg, run package installer, reset memory

* Manual Install
  * [see guide](https://software.intel.com/en-us/android/articles/installation-instructions-for-intel-hardware-accelerated-execution-manager-mac-os-x)
  * [download dmg](https://software.intel.com/en-us/android/articles/intel-hardware-accelerated-execution-manager-end-user-license-agreement-macosx)

* Checks:
  * that it exists:
    `kextstat | grep intel`
    -> look for status message showing that `com.intel.kext.intelhaxm` is loaded
  * to stop (doesn't work):
    `sudo kextunload –b com.intel.kext.intelhaxm`
  * to start (doesn't work):
    `sudo kextload –b com.intel.kext.intelhaxm`
  * to uninstall:
    `sudo /System/Library/Extensions/intelhaxm.kext/Contents/Resources/uninstall.sh`


#### Emulator

* launch
  * from AVD: click 'Start' in appropriate row
  * from CL: `emulator @<avd_name_here>` (include `--verbose` flag for debugging)

* lauch emulator
  * no dice!
  * w/ HAXM: empty white screen
  * w/o HAXM: stuck on floaty android logo screen

* clues:
  * "HAXM driver does not support emulating a 64 bit system image on Intel systems based on Core microarchitecture (Core, Core2 Duo etc.)."
    * source: http://stackoverflow.com/questions/19243490/android-emulator-freezing-osx-10-9-mavericks-with-haxm?rq=1
