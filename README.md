# MyNews Android App

MyNews is a modern Android application designed to deliver personalized news content with features such as authentication, user goals, social sharing, and news bias ratings. This project is structured using best practices for modularity, testability, and maintainability.

## Features

- **User Authentication**: Secure login and registration.
- **Personalized News Feed**: Curated news based on user preferences.
- **News Bias Ratings**: Integrated bias ratings for news sources (see `assets/newsbias/NewsBiasRatings.json`).
- **User Goals**: Track and manage reading goals.
- **Social Sharing**: Share news articles with friends.
- **Modern UI**: Built with Jetpack Compose and Material Design.

## Project Structure

- `app/` - Main Android app module
  - `src/main/java/com/example/mynews/` - Source code
    - `authentication/` - Auth logic
    - `goals/` - User goals
    - `home/` - Home screen and feed
    - `settings/` - App settings
    - `social/` - Social features
    - `user/` - User profile
    - `di/` - Dependency injection
    - `domain/` - Business logic, entities, repositories, use cases
    - `presentation/` - UI components, state, theme
    - `service/` - Service layer
    - `utils/` - Utility classes
  - `assets/newsbias/NewsBiasRatings.json` - News bias ratings data
  - `res/` - Resources (drawables, layouts, values)
  - `AndroidManifest.xml` - App manifest
- `gradle/` - Gradle configuration
- `releases/` - APK release files

## Getting Started

### Prerequisites

- Android Studio (latest recommended)
- JDK 17+
- Gradle (wrapper included)

### Build & Run

1. Clone the repository:
   ```sh
   git clone <repo-url>
   ```
2. Open in Android Studio.
3. Sync Gradle and build the project.
4. Run on an emulator or physical device.

### APK Releases

Find pre-built APKs in the `releases/` folder for direct installation.

### Testing

- Unit tests: `app/src/test/java/com/example/mynews/`
- Instrumented tests: `app/src/androidTest/java/com/example/mynews/`

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

## License

Specify your license here (e.g., MIT, Apache 2.0).

---

For questions or support, contact the project maintainer.
