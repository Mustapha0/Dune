🏜️ DUNE

Rediscover the apps you've forgotten.

DUNE is a desert-inspired Android application that transforms app inactivity into an interactive experience. It helps users discover forgotten applications, visualize how long they have remained unused, and bring them back through an immersive sand-cleaning mechanic.

In DUNE, your unused apps become forgotten relics buried beneath the desert sands. Explore your digital landscape, brush away accumulated dust, and rescue the applications worth keeping.

---

✨ Features

🏜️ 1. Your Personal Digital Desert

- A custom desert-inspired interface built with Jetpack Compose.
- Layered animated desert landscapes.
- Subtle motion effects using the device's rotation-vector sensor when available.
- A dark atmospheric colour palette inspired by sand, sunsets, and desert landscapes.

📱 2. Forgotten App Detection

DUNE uses Android's Usage Statistics API to estimate application inactivity.

- Discover installed launchable applications.
- Identify applications that have not been opened recently.
- Filter applications by 30, 60, or 90 days of inactivity.
- Search applications by name or package identifier.
- View inactivity statistics through an organized dashboard.

🧭 3. Metal Detector

Find the applications that have been forgotten the longest.

The Metal Detector identifies the five applications with the highest inactivity estimates, helping users quickly locate their most neglected apps.

🖌️ 4. Interactive Sand Cleaning

Every forgotten application becomes a buried relic.

- Open an application card to enter its restoration screen.
- Swipe across the sandy surface to remove the virtual dust.
- Watch sand particles move as you clean.
- Track restoration progress through a progress indicator.
- Use Polish Boost to accelerate restoration.
- Enjoy optional haptic feedback and sound effects.

✨ 5. Rescue & Bury System

Rescue: Restore an application's status and launch it directly from DUNE.

Bury: Move an application into DUNE's archive, hiding it from the main application list.

Unbury: Bring archived applications back whenever you want.

Burying an application does not uninstall it or remove its data.

🔔 6. Dust Reminders

DUNE includes optional local notifications.

- Receive reminders about inactive applications.
- Choose a reminder threshold of 30, 60, or 90 days.
- Background inactivity updates through Android WorkManager.
- Notifications can be enabled or disabled in settings.

🎧 7. Ambient Experience

Customize the atmosphere with:

- Optional desert-wind ambience.
- Haptic feedback.
- Interactive sound effects.
- Animated visual effects.

👁️ 8. Preview Mode

Explore DUNE without granting Usage Access.

Preview Mode provides sample applications so users can experience the interface and restoration mechanics before connecting real app-usage information.

---

🔐 Privacy First

DUNE is designed around local data processing.

- No account registration.
- No cloud synchronization.
- No advertising SDK.
- No analytics SDK.
- No internet permission declared in the application manifest.
- Application records are stored locally using Room Database.
- User preferences are stored locally.
- Android backup is disabled.

DUNE uses Android Usage Access to estimate application inactivity. This information remains on the device.

See "PRIVACY_POLICY.md" (PRIVACY_POLICY.md) for additional information.

---

🛠️ Technology Stack

Technology| Purpose
Kotlin| Primary programming language
Jetpack Compose| Declarative user interface
Material 3| UI components and theming
Room Database| Local application data storage
Kotlin Coroutines| Asynchronous operations
WorkManager| Background inactivity updates
Android UsageStatsManager| Application usage information
Android Sensors| Optional motion and parallax effects
Android MediaPlayer| Ambient audio
Gradle Kotlin DSL| Build configuration
GitHub Actions| Automated APK builds

---

📋 Requirements

- Android 8.0 (API 26) or newer.
- Usage Access permission for real application tracking.
- Android notification permission for notifications on supported versions.
- Java Development Kit 17 for development.
- Android SDK 35.

---

🚀 Building the Project

Android Studio

1. Clone the repository:
   
   git clone https://github.com/Mustapha0/Dune.git

2. Open the project in Android Studio.

3. Ensure JDK 17 is configured.

4. Synchronize Gradle dependencies.

5. Select:
   
   Build → Build APK(s)

GitHub Actions

DUNE includes an automated GitHub Actions workflow.

Every push, pull request, or manual workflow dispatch can trigger an Android debug build.

To download the generated APK:

1. Open the repository on GitHub.
2. Navigate to Actions.
3. Select the latest successful build.
4. Download the "dune-debug-apk" artifact.

---

📖 How to Use

1. Open DUNE.
2. Grant Usage Access to enable real inactivity detection, or explore Preview Mode.
3. Browse your forgotten applications.
4. Choose an inactivity filter.
5. Select an application.
6. Swipe across the sand to restore the relic.
7. Rescue the application or bury it in your archive.
8. Return whenever you want to rediscover something forgotten.

---

🎨 Design Philosophy

DUNE is built around a simple metaphor:

Applications are like relics in a desert. The longer they remain untouched, the deeper they become buried beneath the sand.

Rather than presenting inactivity as another statistics dashboard, DUNE turns digital organization into a small interactive journey.

Its visual identity combines:

- Dark atmospheric backgrounds.
- Warm sand and terracotta colours.
- Layered desert landscapes.
- Interactive particle effects.
- Minimalist typography.

---

⚠️ Important Notes

- DUNE estimates inactivity using Android Usage Statistics; it does not measure storage consumption.
- The cleaning animation is visual and does not clear application caches or free storage.
- Burying an application only hides it inside DUNE.
- Rescue launches the selected application; it does not reinstall it.
- Usage Access must be granted for real inactivity estimates.
- Background reminders depend on Android scheduling and notification permissions.

The project should be tested on physical devices before being considered production-ready.

---

📌 Project Information

Project: DUNE
Platform: Android
Language: Kotlin
UI Framework: Jetpack Compose
Minimum Android Version: Android 8.0
Current Version: 1.0

---

Rediscover what you've forgotten. One relic at a time.

🏜️ Welcome to DUNE.
