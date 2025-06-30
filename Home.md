# TicTask Project Wiki

Welcome to the TicTask project wiki! This documentation provides an overview of the project, setup instructions, architecture, and guidelines for contributors.

## Table of Contents

1. Project Overview
2. Getting Started
3. Architecture
4. Development Workflow
5. Testing
6. Deployment
7. Contributing Guidelines
8. Troubleshooting

## Project Overview

TicTask is a Flutter-based task management application designed to help users organize and track their daily activities effectively. The app provides a simple, intuitive interface for creating, managing, and completing tasks.

### Key Features

- Task creation and management
- Task categorization and prioritization
- Progress tracking
- Data persistence using Hive
- Cross-platform support (iOS, Android, Web, Windows, macOS)

### Current Version

The current version is `0.0.3` (as defined in pubspec.yaml).

## Getting Started

### Prerequisites

- Flutter SDK 3.8.0 or later
- Dart SDK (included with Flutter)
- Android Studio or Visual Studio Code with Flutter extensions
- Git

### Setup Instructions

1. **Clone the repository**

```bash
git clone https://github.com/your-organization/tictask.git
cd tictask
```

2. **Install dependencies**

```bash
flutter pub get
```

3. **Run the code generation**

Since the project uses Hive for data persistence, you need to run the code generation:

```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

4. **Run the application**

```bash
flutter run
```

## Architecture

TicTask follows a provider-based architecture pattern for state management.

### Project Structure

```
tictask/
├── assets/
│   ├── images/
│   └── icons/
├── lib/
│   ├── models/         # Data models
│   ├── screens/        # UI screens
│   ├── services/       # Business logic and services
│   ├── providers/      # State management
│   ├── utils/          # Utility functions
│   ├── widgets/        # Reusable UI components
│   └── main.dart       # Entry point
├── test/               # Unit and widget tests
└── pubspec.yaml        # Project configuration
```

### Data Persistence

The app uses Hive, a lightweight and fast key-value database, for local data storage. This allows the app to work offline and provides quick access to data.

## Development Workflow

### Branch Strategy

We follow a branching strategy based on GitFlow:

- `main`: Production-ready code
- `development`: Development branch where features are integrated
- `feature/feature-name`: For new features
- `bugfix/bug-name`: For bug fixes
- `release/x.x.x`: For release preparation

### Merge Process

1. Create a feature/bugfix branch from `development`
2. Implement your changes and commit them
3. Create a pull request to merge into `development`
4. After review and approval, merge into `development`
5. When ready for release, create a release branch
6. After testing, merge the release branch into both `main` and `development`

## Testing

### Types of Tests

- **Unit Tests**: Test individual components in isolation
- **Widget Tests**: Test UI components
- **Integration Tests**: Test the interaction between different parts

### Running Tests

```bash
# Run all tests
flutter test

# Run specific test file
flutter test test/specific_test.dart
```

## Deployment

### Version Management

Version numbers follow semantic versioning (MAJOR.MINOR.PATCH):

1. MAJOR: Incompatible API changes
2. MINOR: Functionality added in a backward-compatible manner
3. PATCH: Backward-compatible bug fixes

The version is defined in pubspec.yaml.

### Building for Different Platforms

#### Android

```bash
flutter build apk --release
```

#### iOS

```bash
flutter build ios --release
```

#### Web

```bash
flutter build web --release
```

#### Desktop (Windows, macOS)

```bash
flutter build windows --release
flutter build macos --release
```

## Contributing Guidelines

### Code Style

- Follow the official Dart style guide
- Use meaningful variable and function names
- Add comments for complex logic
- Format code with `flutter format .`

### Pull Request Process

1. Ensure your code follows the style guidelines
2. Update documentation if necessary
3. Make sure all tests pass
4. Request reviews from team members
5. Address review comments

### Commit Message Format

```
type(scope): description

[optional body]

[optional footer]
```

Types include:
- feat: A new feature
- fix: A bug fix
- docs: Documentation changes
- style: Changes that don't affect code functionality
- refactor: Code changes that neither fix bugs nor add features
- test: Adding or modifying tests
- chore: Changes to build process or auxiliary tools

## Troubleshooting

### Common Issues

#### Build Failures

- Ensure Flutter is up to date: `flutter upgrade`
- Clean the build: `flutter clean`
- Get dependencies again: `flutter pub get`

#### Hive Database Issues

- Regenerate Hive adapters: `flutter pub run build_runner build --delete-conflicting-outputs`
- Check for model changes that might break existing data

#### Performance Issues

- Avoid expensive operations in the build method
- Use const constructors when possible
- Implement proper state management to prevent unnecessary rebuilds

---

This wiki is a living document. If you find any issues or have suggestions for improvements, please open an issue or submit a pull request.