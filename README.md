# Tasc

Tasc is a polished Android task planner built with Kotlin and Jetpack Compose. It organizes
tasks in a timeline for each day, with scheduling, reminders, progress tracking, custom
categories, and flexible visual themes.

## Features

- Browse tasks by date with a continuous date strip and month/year picker
- Create, edit, complete, reject, and delete tasks
- Schedule start and end times, including tasks that cross midnight
- Add folder categories and choose from preset or custom task colors
- Track elapsed progress and automatically mark missed tasks as overdue
- Schedule exact or on-time notifications before a task starts
- Choose compact, normal, or large task cards
- Customize the app theme and task card appearance
- Store tasks locally in SQLite for offline use

## Requirements

- Android Studio with Android SDK 35
- JDK 17
- Android 8.0 (API 26) or newer

## Getting Started

1. Clone the repository and open the project root in Android Studio.
2. Allow Gradle to sync and install the Android SDK components it requests.
3. Create or select an Android virtual device running API 26 or newer.
4. Run the `app` configuration.

You can also build and install from the terminal:

```bash
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

The generated APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

## Development

Run the complete Gradle check:

```bash
./gradlew check
```

Run the app module tests when they are available:

```bash
./gradlew test
```

## Project Structure

- `app/src/main/java/com/mightypen/tasc/` - Main Android application code
- `data/` - SQLite storage, repositories, and saved preferences
- `model/` - Task data models and progress/status calculations
- `ui/` - Compose screens, components, view models, and themes
- `receiver/` - Boot and alarm reminder handling
- `app/src/main/res/` - App resources, icons, strings, and styles

## Storage and Notifications

Tasks are saved locally in the `tasc_local.db` SQLite database. Appearance and preference
settings are stored with Android `SharedPreferences`.

Task reminders use Android notifications and exact alarms. Notification and alarm permissions
may need to be granted by the user; reminders are cancelled automatically when their task is
updated or deleted.
