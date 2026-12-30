# SYNOX Routine (Flutter Android App)

A Material 3 daily routine checkmark app built with **Feature-First Clean Architecture**, **Riverpod 3.x**, and **SharedPreferencesAsync**.

## Built-in Daily Routine
- **5-Day Equipment-Free Home Calisthenics Split** (auto-matches the day of the week):
  - **Mon**: Push
  - **Tue**: Pull
  - **Wed**: Legs
  - **Thu**: Rest / Active Recovery
  - **Fri**: Upper
  - **Sat**: Lower + Core
  - **Sun**: Rest / Active Recovery
- **Daily Skincare**: Morning skincare & night skincare checkmarks
- **Supplementation**: Daily supplement tracking
- **Vegetarian Intermittent Fasting**: High-protein vegetarian meals & skip-dinner fasting checkmark
- **Custom Habits, Streaks & Light/Dark Theme**: Add your own tasks, track consecutive completion streaks, and switch themes.

## Build the Android APK Automatically (No Laptop Needed)
1. Create a new GitHub repository and upload all files from this ZIP (keep `.github/workflows/build_apk.yml` in place).
2. Open the **Actions** tab in your GitHub repo and wait ~3 minutes for **Build Android APK** to finish (or tap **Run workflow**).
3. Open the completed workflow run and download **`SYNOX-Routine-APK`** under **Artifacts**. Unzip and install `app-release.apk` on your Android phone.

## Local Build (Optional)
```bash
flutter create --platforms android --org com.synox --project-name synox_routine .
flutter pub get
flutter test
flutter build apk --release
```
