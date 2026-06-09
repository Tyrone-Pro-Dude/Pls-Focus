# Pls Focus 🎯
**Pls Focus** is a lightweight, offline-first attention management 
application built for Android. Designed with a clean, minimal 
aesthetic inspired by modern productivity tools, it helps users 
reclaim their attention by automatically blocking Instagram Reels 
and YouTube Shorts — training the prefrontal cortex to break 
short-form content addiction over time.

---

## ✨ Features
- **Automatic Reels Blocking:** Detects and exits Instagram Reels 
  instantly, including hidden entry points from the home feed.
- **Automatic Shorts Blocking:** Detects and exits YouTube Shorts 
  via the bottom navigation and direct Shorts player.
- **Independent Platform Toggles:** Enable or disable blocking 
  for Instagram and YouTube separately.
- **Weekly Stats Dashboard:** Visual bar chart showing daily 
  screen time across the week with most used app tracking.
- **Block Counter:** Tracks how many times Pls Focus saved you 
  from mindless scrolling this week.
- **Local-First & Private:** Runs 100% on-device with zero data 
  collection, no remote servers, and no external trackers.
- **Accessibility Setup Guide:** Built-in step-by-step helper 
  for Android 13+ restricted settings onboarding.

---

## 🛠️ Architecture & Tech Stack
- **UI Framework:** 100% Declarative **Jetpack Compose** 
  with Material3 light theming.
- **Background Service:** Android **AccessibilityService** API 
  for real-time UI node monitoring and automated navigation.
- **Usage Analytics:** **UsageStatsManager** for on-device 
  screen time tracking with zero data leaving the device.
- **State Persistence:** **SharedPreferences** for lightweight 
  toggle and session state management.
- **Concurrency:** Kotlin Coroutines for non-blocking 
  background operations.

---

## 📂 Project Structure
- `manifests/` — App permissions, service declarations, 
  and launcher configuration.
- `kotlin+java/` — MainActivity, FocusAccessibilityService, 
  and BootReceiver with clean separation of concerns.
- `res/` — Adaptive launcher icons, accessibility service 
  config XML, and theme resources.

---

## 🚀 Getting Started
1. Clone this repository: 
   `git clone https://github.com/YOUR_USERNAME/Pls-Focus.git`
2. Open the project in **Android Studio**.
3. Sync Gradle files to download all dependencies.
4. Connect your Android device via USB or Wireless Debugging.
5. Hit **Run** and enable Accessibility Service when prompted.

> ⚠️ Android 13+ users: If Accessibility Settings appears 
> restricted, go to Settings → Apps → Pls Focus → ⋮ → 
> Allow Restricted Settings, then re-enable.

---

## 🔒 Privacy
Pls Focus does not collect, store, or transmit any personal 
data. The Accessibility Service is used solely for navigation 
automation. No screen content is ever read or recorded.
Full privacy policy: https://sites.google.com/view/plsfocusapp

---

## ☕ Support
Pls Focus is free forever. If it helped you reclaim your 
focus, consider supporting via UPI inside the app.
