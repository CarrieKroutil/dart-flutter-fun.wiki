Welcome to the dart-flutter-fun wiki!

# Learn Basics

Learning resources:
- Learn Flutter via https://flutter.dev/learn
- If you prefer video documentation, consider: https://www.youtube.com/c/flutterdev


# Install Steps

## Flutter (and Dart)

Go to [Flutter's install page](https://docs.flutter.dev/install) and click "Install with VSCode" 

OR 

Go the manual route via https://docs.flutter.dev/install/manual

Also helpful to watch these steps outlined in [this Udemy course](https://www.udemy.com/course/learn-flutter-dart-to-build-ios-android-apps/learn/lecture/37213684#overview).

**Confirm Setup**

In terminal, run the following to ensure setup was successful:
- `flutter --version`
- `dart --version`
- `which flutter` - to see where it is running from on your machine
- `flutter doctor` - to see if everything is prepared for flutter development on your system

**Pro Tips**

To show / hide hidden files on Mac, go to your user folder and press: CMD + Shift + .

Follow [these steps](https://docs.flutter.dev/install/add-to-path) to ensure Flutter is added to your PATH.

## Xcode

Follow steps outlined in https://docs.flutter.dev/platform-integration/ios/setup

High level:
- Install Xcode from the Mac App Store. Open once to accept license agreement.
- Set up Xcode command-line tools, download prerequisite tooling, and install Rosetta if on Apple Silicon.
- Set up iOS emulator - https://docs.flutter.dev/platform-integration/ios/setup#set-up-devices
    - Then open simulator via `open -a Simulator` --> right click on icon in toolbar to pick which device and change options.

## Android Studio

Follow steps outlined in https://developer.android.com/studio/install

High level:
- Download installer, then drag-and-drop into Applications folder
- Open Android Studio and run through "Custom" setup wizard to finish install
    - On Welcome screen, click on "More Actions" --> "SDK Manager" to install some additional pieces:
        - Under "SDK Platforms" tab, check the latest android version at the time of install
        - Under "SDK Tools" tab, ensure Android SDK Build-Tools, Android Emulator, and Android SDK Platform-Tools are installed
            - Check Android SDK Command-line Tools and then click "OK"
- Run `flutter doctor` again in the terminal to see green check marks or fix whatever is needed
    - E.g. needing to run `flutter doctor --android-licenses` to accept some additional licenses
- Set up Android emulator - https://docs.flutter.dev/platform-integration/android/setup
    - Set up hypervisor - https://developer.android.com/studio/run/emulator-acceleration#hypervisors
        - Per [here](https://developer.android.com/studio/run/emulator-acceleration#vm-mac) - on macOS, the Android Emulator uses the built-in [Hypervisor.Framework](https://developer.apple.com/documentation/hypervisor), which requires the macOS v10.10 (Yosemite) and higher. However, Android Studio may require higher version for the macOS. In such cases, follow the Android Studio system requirements.
    - On Welcome screen, click on "More Actions" --> "Virtual Device Manager" - in top left, click "Create Virtual Device"
        - Pick a device and ensure under "Additional settings" tab, in "Emulated Performance" section - choose "Hardware" for Graphics acceleration. (Unless it causes problems, then switch to "Automatic")

## IDE

Use VSCode to get started, and install the "Flutter" extension provided by Dart Code (has over 12 million downloads in Dec. 2025)

Get Jetbrains IDE for six months free using code provided in "Course Setup" section [here](https://www.udemy.com/course/learn-flutter-dart-to-build-ios-android-apps/learn/lecture/44018186#overview) in Udemy course.

# Quick Start

1. Create a new `flutter_projects` folder
1. In a terminal, cd into new folder and run `flutter create first_app` to create new folder with app

In order to run your application, type:

``` shell
$ cd first_app
$ flutter run
```

Your application code is in first_app/lib/main.dart. 

Start up an emulator via VSCode:
1. To open the command palette in VSCode, click "shift + cmd + p" 
1. Type flutter emu and choose "Launch Emulator"
1. Pick an emulator to start up

NOTE: this is easier than opening up Android Studio to start up an android device.

VSCode's status bar shows the running emulator. 
- To enable, go to View --> Appearance --> check "Status Bar"
- Clicking on running emulator opens command palette to change running device

Ways to start up app:
- In \lib\main.dart file above the `void main() {` method, click an option - "Run | Debug | Profile"
- In terminal, type `flutter run`
- Right-click \lib\main.dart file and choose "Start Debugging" or "Run Without Debugging" options

# Flutter Blog

Recent articles to check out:
- [Announcing Flutter 3.38 & Dart 3.10: Building the future of apps](https://blog.flutter.dev/announcing-flutter-3-38-dart-3-10-building-the-future-of-apps-503429eeb685)