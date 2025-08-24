This is a new [**React Native**](https://reactnative.dev) project, bootstrapped using [`@react-native-community/cli`](https://github.com/react-native-community/cli).

# Getting Started

> **Note**: Make sure you have completed the [Set Up Your Environment](https://reactnative.dev/docs/set-up-your-environment) guide before proceeding.

## Step 1: Start Metro

First, you will need to run **Metro**, the JavaScript build tool for React Native.

To start the Metro dev server, run the following command from the root of your React Native project:

```sh
# Using npm
npm start

# OR using Yarn
yarn start
```

## Step 2: Build and run your app

With Metro running, open a new terminal window/pane from the root of your React Native project, and use one of the following commands to build and run your Android or iOS app:

### Android

```sh
# Using npm
npm run android

# OR using Yarn
yarn android
```

### iOS

For iOS, remember to install CocoaPods dependencies (this only needs to be run on first clone or after updating native deps).

The first time you create a new project, run the Ruby bundler to install CocoaPods itself:

```sh
bundle install
```

Then, and every time you update your native dependencies, run:

```sh
bundle exec pod install
```

For more information, please visit [CocoaPods Getting Started guide](https://guides.cocoapods.org/using/getting-started.html).

```sh
# Using npm
npm run ios

# OR using Yarn
yarn ios
```

If everything is set up correctly, you should see your new app running in the Android Emulator, iOS Simulator, or your connected device.

## 🔄 Replace Bundle

This guide shows you how to modify and replace the JavaScript bundle in a built APK file.

### Prerequisites

Make sure you have the following tools installed:
- [APKTool](https://ibotpeaches.github.io/Apktool/) for unpacking/packing APKs
- Android SDK Build Tools (for APK signing)

### Step-by-step Process

#### 1. Build the Release APK

```bash
cd android
./gradlew assembleRelease
```

#### 2. Extract the APK Contents

```bash
apktool d app/build/outputs/apk/release/app-release.apk -o app_src
```

#### 3. Modify Your JavaScript Bundle

- Open `app_src/assets/index.android.bundle`
- Search for example for `"Read the docs"` text and change it to whatever you want


#### 4. Pack the APK

```bash
apktool b app_src -o app-updated.apk
```

#### 5. Generate Debug Keystore (if needed)

If you don't have a debug keystore, generate one:

```bash
keytool -genkeypair \
  -v \
  -keystore ~/.android/debug.keystore \
  -storepass android \
  -alias androiddebugkey \
  -keypass android \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000 \
  -dname "CN=Android Debug,O=Android,C=US"
```

#### 6. Sign the APK

```bash
~/Library/Android/sdk/build-tools/35.0.0/apksigner sign \
  --ks ~/.android/debug.keystore \
  --ks-key-alias androiddebugkey \
  --ks-pass pass:android \
  --key-pass pass:android \
  app-updated.apk
```

#### 7. Install the Updated APK and verify that the JS is updated without rebuilding!

```bash
adb install -r app-updated.apk
```
