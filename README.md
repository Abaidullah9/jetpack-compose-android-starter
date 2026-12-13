# Jetpack Compose Android Starter

A modern **Kotlin + Jetpack Compose** Android application template configured with **Material 3**, **Gradle Kotlin DSL**, and edge-to-edge rendering.

---

## Highlights

- **Declarative UI:** Built with Jetpack Compose BOM, Material 3 (`androidx.compose.material3`), and `@Preview` support.
- **Modern Android Setup:** Edge-to-edge display enabled via `enableEdgeToEdge()`, Java 11 target compatibility, and version-catalog dependency management (`gradle/libs.versions.toml`).
- **Test Harness Ready:** Pre-configured JUnit 4 unit tests (`app/src/test/`) and Compose UI instrumentation tests (`app/src/androidTest/`).

---

## Tech Stack

| Component | Details |
|---|---|
| **Language** | Kotlin |
| **UI Toolkit** | Jetpack Compose + Material 3 |
| **SDK Targets** | Min SDK 24 · Compile & Target SDK 36 |
| **Build System** | Gradle Kotlin DSL (`build.gradle.kts`) + Version Catalog |

---

## Quick Start

Open in **Android Studio** or run from the terminal with the Gradle wrapper:

```bash
./gradlew assembleDebug
./gradlew test
```
