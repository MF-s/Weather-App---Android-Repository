# Weather App (Android Version)

A mobile weather application built using the **Quasar Framework** (Vue.js 3) and integrated with the **OpenWeather API**. This repository contains the mobile-focused codebase configured for Android devices.

---

## 💻 Looking for the Web & Desktop Version?
The full-featured desktop (Windows/Linux) and web versions of this application are maintained in a separate repository. The desktop version also includes advanced features such as Light/Dark themes and a Favorites system:
👉 **[Weather App - Web & Desktop Repository](https://github.com/MF-s/Weather-web-app-quasar)**

---

## ✨ Features (Android Version)

* **Real-Time Weather Search:** Look up current weather conditions for any city globally using the OpenWeather API.
* **Essential Meteorology Data:** Displays temperature, humidity, wind speed, atmospheric pressure, and dynamic weather condition icons.
* **5-Day Forecast:** Simulated 5-day weather forecast to check upcoming conditions.
* **Google Maps Integration:** Embedded interactive map showing the precise geographical location of the selected city.

---

## 🛠 Tech Stack

* **Frontend Framework:** Quasar (Vue.js 3)
* **Mobile Wrapper/Bridge:** Capacitor / Cordova
* **Native IDE:** Android Studio (used for final compilation and APK generation)
* **APIs Used:** OpenWeather API, Google Maps API

---

## 🚀 How to Run & Build via Android Studio

Since the project uses Android Studio for native building, follow these steps to set up and compile the APK:

### Prerequisites
* [Node.js](https://nodejs.org/) installed.
* [Android Studio](https://developer.android.com/studio) installed and configured with the Android SDK.

### Setup Instructions
1. Clone this repository:
```bash
   git clone [https://github.com/MF-s/Weather-App---Android-Repository](https://github.com/MF-s/Weather-App---Android-Repository)
```

2. Navigate into the project directory:

```Bash
   cd Weather-App---Android-Repository
```

3. Install frontend dependencies:

```Bash
   npm install
```

4. Build the web assets:

```Bash
   quasar build
```

5. Sync the compiled assets with the native Android project (depending on your bridge, usually Capacitor):

```Bash
   npx cap sync android
```
# Building the APK

1. Open Android Studio.

2. Select Open an Existing Project and choose the android folder located inside this project directory.

3. Wait for Gradle to finish indexing and syncing the project.

4. To build the ready-to-install mobile app:

  - Go to the top menu: Build > Build Bundle(s) / APK(s) > Build APK(s).

5. Once complete, Android Studio will show a notification. Click Locate to find your compiled app-debug.apk file.

## 📦 Download APK

If you just want to install and try the app on your Android device without building the code, you don't need to install Android Studio!

Go straight to the Releases section of this repository and download the latest .apk file directly to your smartphone.