# CLAUDE.md - Development Context and Project Status

**Last Updated**: November 16, 2025
**Repository**: Google AI Samples (ai-samples)
**Branch**: claude/add-project-documentation-01465mpuEZiheCwUMVLJkncb

---

## Project Overview

**Google AI Samples** is an official Google repository containing a curated collection of Android applications demonstrating how to integrate Google's Generative AI capabilities into Android apps. The project showcases both on-device (Gemini Nano) and cloud-based (Gemini 2.0 Flash, Imagen) AI models.

### Key Facts
- **Purpose**: Educational resource and reference implementation for Android AI integration
- **Owner**: Google Android Team
- **License**: Apache 2.0
- **Status**: Actively maintained, not open for external contributions
- **Platform**: Android (API 24-35)
- **Language**: Kotlin 2.1.0 with Java 17 support
- **Build System**: Gradle 8.8.0 with version catalogs

---

## Repository Structure

```
ai-samples/
├── gemini-nano/                          # On-device Gemini Nano examples
│   ├── app/                             # Main Android app
│   ├── build.gradle                     # Project configuration
│   ├── README.md                        # Quick start guide
│   └── gradle/                          # Build tools
│
├── ai-catalog/                          # Unified Android AI Sample Catalog
│   ├── app/                             # Main catalog application
│   │   ├── src/main/java/               # Kotlin/Java source code
│   │   │   ├── CatalogApp.kt           # Application entry point
│   │   │   ├── MainActivity.kt         # Main activity
│   │   │   └── CatalogScreen.kt        # Sample list UI (Compose)
│   │   └── src/main/res/                # Resources (images, strings, etc.)
│   │
│   ├── samples/                         # Individual sample implementations
│   │   ├── gemini-chatbot/              # Simple chatbot (Gemini 2.0 Flash)
│   │   ├── gemini-multimodal/           # Text+Image→Text (Gemini 2.0 Flash)
│   │   ├── gemini-video-summarization/  # Video summarization (Gemini 2.0 Flash)
│   │   ├── genai-summarization/         # Text summarization (Gemini Nano)
│   │   ├── genai-image-description/     # Image description (Gemini Nano)
│   │   ├── genai-writing-assistance/    # Proofreading/rewriting (Gemini Nano)
│   │   ├── imagen/                      # Image generation (Imagen)
│   │   └── magic-selfie/                # Subject segmentation + image generation
│   │
│   ├── build.gradle.kts                 # KTS-style build configuration
│   ├── settings.gradle.kts              # Module definitions
│   ├── gradle/libs.versions.toml        # Centralized dependency versions
│   └── README.md                        # Detailed getting started guide
│
├── .github/workflows/
│   └── build-gemini-nano.yml            # GitHub Actions CI/CD for gemini-nano
│
├── .gitignore                           # Excludes google-services.json
├── README.md                            # High-level repository overview
└── CLAUDE.md                            # This file - development context
```

---

## Key Technologies & Dependencies

### Core Framework
- **Build System**: Gradle 8.8.0 (AGP) with Kotlin DSL
- **Language**: Kotlin 2.1.0, Java 17+
- **Min SDK**: 24 (AI Catalog), 31 (Gemini Nano)
- **Target SDK**: 34-35

### UI Framework
- **Jetpack Compose**: 2025.01.00 BOM - Modern declarative UI
- **AndroidX**:
  - Navigation Compose 2.8.5 (screen routing)
  - Activity Compose 1.10.0 (integration)
  - Lifecycle Runtime 2.8.7 (lifecycle management)
  - Material3 1.3.1 (design system)

### AI/ML Integration
- **Firebase AI Logic**: 1.x (cloud-based Gemini models)
- **Google AI Edge SDK**: 0.0.1-exp01 (on-device Gemini Nano)
- **ML Kit GenAI**: 1.0.0-beta1
  - Text summarization
  - Image description
  - Proofreading
  - Rewriting
- **Google ML Kit Subject Segmentation**: For magic-selfie sample
- **Imagen**: Image generation via Firebase

### Dependencies & Libraries
- **Hilt**: 2.51.1 (dependency injection)
- **Kotlin Symbol Processing (KSP)**: 1.0.29 (code generation)
- **Kotlinx Serialization**: 1.6.2 (JSON/data serialization)
- **Coil Compose**: 3.1.0 (image loading)
- **Media3/ExoPlayer**: 1.6.1 (video playback)
- **Google GMS**: 4.4.2 (Google Play Services)

---

## Project Status & Recent Work

### Latest Commits (Recent History)
```
2e0c14c - Firebase AI Logic and Imagen update (#41)              [CURRENT]
2b19309 - Add Gemini Nano Android App build workflow (#34)
a0e3098 - Update .gitignore to exclude google-services.json
5768038 - Apply consistent styling across examples (#31)
e128a4b - Fix bottom modal sheet to draw behind nav bar (#30)
b0fe943 - Update Readme, fix tags, fix Video sample UI (#28)
```

### What's Working Well ✅

1. **Modern Architecture**
   - Jetpack Compose UI is clean, maintainable, and testable
   - Hilt dependency injection provides excellent modularity
   - Kotlin-first approach aligns with Android best practices
   - Type-safe Gradle with version catalogs

2. **AI Capability Coverage**
   - Both on-device and cloud models demonstrated
   - Multimodal examples (text, images, video)
   - Multiple model options (Gemini Nano, Gemini 2.0 Flash, Imagen)
   - Clear separation of sample concerns

3. **Build & CI/CD**
   - GitHub Actions workflow for automated builds
   - Gradle caching for fast builds
   - Consistent configuration across projects
   - Proper exclusion of sensitive files (google-services.json)

4. **Documentation Structure**
   - Clear README files at project level
   - Sample descriptions in main README
   - License clearly stated

### Known Issues & Limitations ⚠️

1. **Firebase Configuration Complexity**
   - Manual google-services.json setup required
   - Complex Firebase project initialization for new developers
   - No step-by-step Firebase setup guide in repository

2. **On-Device Model Limitations**
   - Gemini Nano requires AICore installed on device
   - Testing restricted to specific Android devices/emulators
   - Difficult for developers without compatible hardware

3. **Documentation Gaps**
   - Minimal sample-specific documentation
   - No detailed API references for samples
   - Missing troubleshooting guides
   - No setup verification instructions

4. **Sample Scalability**
   - Currently 8 samples - adding more needs clear patterns
   - No sample template/boilerplate generator
   - Documentation maintenance burden increases with each new sample

5. **Testing Infrastructure**
   - Minimal unit test coverage
   - Only gemini-nano has CI/CD (missing ai-catalog)
   - No instrumented test suite

6. **Production Readiness**
   - Explicitly demo code, not production-ready
   - Missing error handling patterns
   - No logging, analytics, or monitoring examples
   - Refers to external "Now in Android" for production patterns

---

## Development Workflow

### Setting Up Development Environment

1. **Prerequisites**
   ```bash
   - Android Studio (latest)
   - JDK 17+
   - Gradle 8.8.0+ (usually bundled)
   - Android SDK with API 34-35
   ```

2. **Clone and Setup**
   ```bash
   git clone https://github.com/android/ai-samples.git
   cd ai-samples
   ```

3. **For AI Catalog (Cloud Models)**
   ```bash
   - Create Firebase project
   - Download google-services.json
   - Place in ai-catalog/app/
   - Open in Android Studio
   - Sync Gradle
   - Run on device/emulator
   ```

4. **For Gemini Nano (On-Device)**
   ```bash
   - Open gemini-nano/ folder
   - Ensure device has AICore installed
   - Sync Gradle
   - Run on device
   ```

### Branch Structure

This project uses a single main branch for production. Development work is tracked on feature branches like:
- `claude/add-project-documentation-01465mpuEZiheCwUMVLJkncb` (current development)

### Making Changes

1. **Create/checkout feature branch**
   ```bash
   git checkout -b claude/your-feature-name-sessionid
   ```

2. **Make changes following project conventions**
   - Use Kotlin for new code
   - Follow Google Android style guide
   - Maintain Jetpack Compose patterns
   - Add Hilt annotations for DI

3. **Test locally**
   ```bash
   # For gemini-nano
   cd gemini-nano && ./gradlew :app:assembleDebug

   # For ai-catalog (specific sample)
   cd ai-catalog && ./gradlew :samples:gemini-chatbot:assembleDebug
   ```

4. **Commit with clear messages**
   ```bash
   git commit -m "Add/Fix/Update: description of change"
   ```

5. **Push to feature branch**
   ```bash
   git push -u origin claude/your-feature-name-sessionid
   ```

---

## Key Files & Entry Points

### Gemini Nano Sample
- **Entry Point**: `gemini-nano/app/src/main/java/EntryChoiceActivity.kt`
- **Build Config**: `gemini-nano/app/build.gradle`
- **Main Logic**: Various Kotlin/Java files in `app/src/main/java/`

### AI Catalog Application
- **Entry Point**: `ai-catalog/app/src/main/kotlin/CatalogApp.kt`
- **Main Activity**: `ai-catalog/app/src/main/kotlin/MainActivity.kt`
- **Catalog UI**: `ai-catalog/app/src/main/kotlin/CatalogScreen.kt`
- **Build Config**: `ai-catalog/build.gradle.kts`
- **Dependencies**: `ai-catalog/gradle/libs.versions.toml`

### Individual Samples
Each sample lives in `ai-catalog/samples/<sample-name>/` with:
- `src/main/kotlin/` - Implementation code
- `src/main/res/` - UI resources
- `build.gradle.kts` - Module dependencies

---

## Common Development Tasks

### Adding a New Sample

1. **Create sample directory**
   ```bash
   mkdir -p ai-catalog/samples/my-new-sample/src/main/kotlin
   mkdir -p ai-catalog/samples/my-new-sample/src/main/res
   ```

2. **Create build.gradle.kts** with dependencies

3. **Implement sample code** following existing sample patterns

4. **Update settings.gradle.kts** to include new module:
   ```kotlin
   include(":samples:my-new-sample")
   ```

5. **Add to CatalogScreen.kt** to expose in UI

### Running Tests

```bash
# Gemini Nano tests
cd gemini-nano && ./gradlew test

# AI Catalog tests (if any)
cd ai-catalog && ./gradlew test
```

### Building Release APK

```bash
# For gemini-nano
cd gemini-nano && ./gradlew :app:assembleRelease

# For ai-catalog
cd ai-catalog && ./gradlew :app:assembleRelease
```

---

## Next Steps & Recommendations

### Priority 1: Documentation (HIGH)
- [ ] Expand individual sample READMEs with detailed setup
- [ ] Add step-by-step Firebase configuration guide
- [ ] Create troubleshooting FAQ
- [ ] Document sample architecture patterns

### Priority 2: Testing (MEDIUM)
- [ ] Extend CI/CD to build all ai-catalog samples
- [ ] Add unit tests for core logic
- [ ] Create instrumented tests for UI samples
- [ ] Set up code coverage tracking

### Priority 3: Sample Expansion (MEDIUM)
- [ ] Create sample template/boilerplate
- [ ] Add more diverse AI capabilities (speech, object detection, etc.)
- [ ] Progressive complexity levels (basic → advanced)
- [ ] Real-time streaming examples

### Priority 4: Developer Experience (MEDIUM)
- [ ] Sample generation Gradle tasks
- [ ] Improved error messages
- [ ] Local development vs Firebase mode switching
- [ ] Gradle task for running specific samples

### Priority 5: Production Patterns (LOW)
- [ ] Error handling best practices
- [ ] Logging and analytics examples
- [ ] Performance monitoring
- [ ] Network resilience patterns

---

## Useful Links & References

- **Official Documentation**
  - [Android AI Overview](https://developer.android.com/ai)
  - [Gemini Nano on Android](https://developer.android.com/ai/gemini-nano-experimental)
  - [Firebase AI Logic](https://firebase.google.com/docs/ai-logic)
  - [ML Kit GenAI](https://developers.google.com/ml-kit/genai)

- **Related Repositories**
  - [Now in Android](https://github.com/android/nowinandroid) - Production best practices
  - [Google AI for Android](https://ai.google.dev/)

- **Build & Configuration**
  - Gradle: `ai-catalog/gradle/libs.versions.toml`
  - Android: `build.gradle.kts` files in each module

---

## Contact & Support

- **Issue Reporting**: [GitHub Issues](https://github.com/android/ai-samples/issues)
- **Repository**: https://github.com/android/ai-samples
- **License**: Apache 2.0

---

## Session Information

This document was generated as part of comprehensive repository documentation work. For questions or updates, refer to the official repository documentation and GitHub issues.

**Session Branch**: `claude/add-project-documentation-01465mpuEZiheCwUMVLJkncb`
