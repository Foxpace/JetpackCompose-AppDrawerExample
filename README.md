<p align="center">
  <img src="docs/images/readme/icon.svg" width="132" alt="Navigation drawer in Compose icon">
</p>

<h1 align="center">Navigation drawer in Compose</h1>

<p align="center">
  Connect a Material 3 drawer to Home, Settings, and About.
</p>

<p align="center">
  <img alt="Android API 27+" src="https://img.shields.io/badge/Android-API%2027%2B-26885E?logo=android&amp;logoColor=white">
  <img alt="Language Kotlin" src="https://img.shields.io/badge/Language-Kotlin-7F52FF?logo=kotlin&amp;logoColor=white">
  <img alt="UI Jetpack Compose" src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?logo=jetpackcompose&amp;logoColor=white">
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/License-MIT-228363"></a>
</p>

## The idea

Tapping a drawer item should close the drawer. Whether it should also navigate depends on what is already selected. This example keeps the current selection in the drawer and lets the surrounding screen decide how to change routes.

## Try it

Install Android SDK Platform 34. Use a device or emulator running API 27 or later.

```sh
sh gradlew :app:installDebug
```

Finish onboarding, open the drawer, and choose Settings. Open it again and tap Settings a second time. The drawer closes without sending another navigation event. Pick About to compare the two paths.

## Where to look

- [MainCompose.kt](app/src/main/java/com/tomasrepcik/appdrawer/MainCompose.kt) connects `ModalNavigationDrawer` to the navigation host.
- [AppDrawerContent.kt](app/src/main/java/com/tomasrepcik/appdrawer/app/ui/components/appdrawer/AppDrawerContent.kt) tracks the selected item, closes the drawer, and forwards new selections.

[Read the original tutorial](https://medium.com/@tomas-repcik/material-3-navigation-drawer-with-android-jetpack-compose-eda9285f9f4c)
