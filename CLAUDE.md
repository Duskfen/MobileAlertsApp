# CLAUDE.md - AI Assistant Guide for Mobile Alerts Client

## Project Overview

**Mobile Alerts Client** is a cross-platform Flutter application for monitoring IoT sensor data from Mobile Alerts weather and environmental sensors. The app fetches sensor measurements from the data199.com API and provides visualization through charts and timelines.

- **Package**: `mobile_alerts_client`
- **Version**: 1.0.0+11
- **App ID**: `at.duskfen.mobile_alerts_client`
- **Dart SDK**: >=2.19.0 <3.0.0
- **Platforms**: Android (minSdk 21), iOS, Web, Linux, macOS, Windows

## Repository Structure

```
MobileAlertsApp/
├── mobile_alerts_client/          # Main Flutter application
│   ├── lib/                       # Source code
│   │   ├── main.dart              # App entry point
│   │   ├── globals.dart           # Utility functions (date formatting)
│   │   ├── Model/                 # Data models
│   │   │   └── device/
│   │   │       ├── device.dart           # Device model (ChangeNotifier)
│   │   │       ├── device_type.dart      # 20+ sensor type definitions
│   │   │       ├── data_type.dart        # Data classification (continuous/nominal)
│   │   │       ├── registered_devices.dart # State management for all devices
│   │   │       └── measurements/
│   │   │           ├── measurement.dart  # Measurement entity
│   │   │           ├── fetch_error.dart  # Error handling
│   │   │           └── wind_directions.dart
│   │   │
│   │   ├── Domain/                # Repository layer
│   │   │   └── device_repository.dart  # Isar database operations
│   │   │
│   │   ├── Views/                 # UI layer
│   │   │   ├── homepage/
│   │   │   │   ├── homepage.dart         # Main page with Provider
│   │   │   │   ├── device_list.dart      # Reorderable device list
│   │   │   │   ├── device_card.dart      # Device display widget
│   │   │   │   ├── device_context_menu.dart
│   │   │   │   ├── default_app_bar.dart  # Theme-aware app bar
│   │   │   │   └── Measurements/
│   │   │   │       ├── measurement_content.dart
│   │   │   │       └── measurement_error_content.dart
│   │   │   │
│   │   │   └── deviceDetails/
│   │   │       ├── device_details.dart   # Detail page with tabs
│   │   │       ├── measurement_list.dart # Measurement table
│   │   │       ├── measurement_compact.dart
│   │   │       └── chart_page/
│   │   │           ├── chart_page.dart   # Chart selector
│   │   │           ├── line_chart.dart   # Time series visualization
│   │   │           └── bar_chart.dart    # Category visualization
│   │   │
│   │   └── Backgroundservice/     # Background tasks (currently disabled)
│   │       ├── poll_devices.dart
│   │       └── callback_dispatcher.dart
│   │
│   ├── android/                   # Android platform (Kotlin, Gradle)
│   ├── ios/                       # iOS platform (Swift)
│   ├── linux/, macos/, windows/   # Desktop platforms
│   ├── web/                       # Web platform
│   ├── assets/                    # App icons and images
│   ├── pubspec.yaml               # Dependencies
│   ├── analysis_options.yaml      # Linting rules
│   └── build.yaml                 # Code generation config
│
└── artwork/                       # Design assets
```

## Technology Stack

| Category | Technology |
|----------|------------|
| Framework | Flutter with Material Design 3 |
| Language | Dart |
| State Management | Provider (ChangeNotifier pattern) |
| Database | Isar (local NoSQL) |
| HTTP Client | http package |
| JSON Serialization | dart_json_mapper |
| Charts | mrx_charts |
| Theming | dynamic_color (system theme support) |
| Linting | flutter_lints |

## Architecture Pattern

The app follows a **clean architecture** pattern with three main layers:

1. **Model Layer** (`lib/Model/`): Business entities and logic
   - `Device` extends `ChangeNotifier` for reactive updates
   - `Measurement` stores raw JSON data with typed accessors
   - `DeviceType` enum defines 20+ sensor types with their properties

2. **Domain Layer** (`lib/Domain/`): Repository pattern for data access
   - `DeviceRepository` is a singleton managing Isar operations
   - All database operations are synchronous (async had issues)
   - Auto-deletes measurements older than 365 days

3. **View Layer** (`lib/Views/`): UI widgets
   - Uses Provider for state injection
   - Periodic polling every 10 seconds (rate-limited to 15 min intervals)
   - Theme toggle (light/dark/system)

## Key Commands

### Development

```bash
# Navigate to Flutter app
cd mobile_alerts_client

# Get dependencies
flutter pub get

# Run code generation (required after model changes)
flutter pub run build_runner build

# Run the app
flutter run

# Run with specific platform
flutter run -d chrome    # Web
flutter run -d linux     # Linux desktop
flutter run -d android   # Android
```

### Building

```bash
# Build release APK
flutter build apk --release

# Build release for web
flutter build web

# Build for Linux
flutter build linux
```

### Code Quality

```bash
# Run analyzer
flutter analyze

# Format code
dart format lib/
```

## Coding Conventions

### Dart/Flutter Style

- Use `const` constructors where possible
- Named constructors for factory methods: `Device.createFetchDevice()`
- Suffix generated files with `.g.dart`
- Use `part` directive for generated code
- Private methods prefixed with underscore: `_fetchDevice()`

### State Management

- Extend `ChangeNotifier` for reactive models
- Call `notifyListeners()` after state changes
- Use `unawaited()` for fire-and-forget async operations (linting rule)
- Provider injection at widget tree level (see `homepage.dart`)

### Annotations

```dart
// Isar database
@Collection()      // Mark class for database
@ignore            // Exclude field from database
@enumerated        // Store enum as int

// JSON serialization
@JsonSerializable()
@JsonProperty(ignore: true)
```

### File Organization

- One class per file (matching filename in snake_case)
- Group related files in subdirectories
- Views organized by feature (homepage, deviceDetails)
- Measurements in their own subdirectory

### Date Formatting

Use `Globals` class for consistent date formatting:
```dart
Globals.dateFormat(date)   // Smart: time only for today, full otherwise
Globals.onlyDate(date)     // dd.MM.yyyy
Globals.onlyTime(date)     // HH:mm
```

## API Integration

- **Endpoint**: `https://www.data199.com/api/pv1/device/lastmeasurement`
- **Method**: POST with `deviceids=<ID>` body
- **Content-Type**: `application/x-www-form-urlencoded`
- Device IDs are 12-character hex strings (converted to uppercase)
- Device type is inferred from first 2 characters of ID (id01, id02, etc.)

## Data Flow

```
User adds device ID
    ↓
Device.getNewMeasurement() → POST to API
    ↓
Parse JSON response → Create Measurement
    ↓
Store in Isar via DeviceRepository
    ↓
Device.notifyListeners() → UI updates
    ↓
RegisteredDevices.updateDeviceData() (every 10s, rate-limited)
```

## Important Implementation Notes

1. **Synchronous DB operations**: Isar async operations had issues; sync versions are used
2. **Rate limiting**: API requests limited to 15-minute intervals per device
3. **Background service**: Workmanager integration is commented out (not working)
4. **Measurement cleanup**: Measurements older than 365 days are auto-deleted
5. **Device ordering**: Users can reorder devices; order is persisted

## Adding a New Device Type

1. Add enum value in `lib/Model/device/device_type.dart`
2. Define `measurementProperties` map entries for the new type
3. Add appropriate data type classification in `data_type.dart`
4. Run code generator: `flutter pub run build_runner build`

## Testing

Currently no test files exist in the repository. When adding tests:

```bash
# Run tests
flutter test

# Run with coverage
flutter test --coverage
```

Tests should be placed in:
- `test/` directory for unit and widget tests
- `integration_test/` for integration tests

## Common Issues

- **JSON mapper not found**: Run `flutter pub run build_runner build`
- **Isar schema mismatch**: Delete app data and restart
- **API timeout**: Device will retry after 15 minutes (error state)
- **Theme not updating**: Check `MainApp.themeNotifier` is properly connected

## Git Workflow

- Main development on feature branches
- Keep commits focused and descriptive
- Run `flutter analyze` before committing
- Recent commits focus on maintenance (version bumps, data cleanup, warning fixes)
