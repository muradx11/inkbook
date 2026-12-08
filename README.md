# InkBook

> A premium digital notebook application for Android tablets and phones.

---

## Architecture Overview

InkBook follows **Clean Architecture** with **MVVM** layering, using **Provider** for reactive state management.

```
Presentation Layer  →  screens/, widgets/, providers/
Domain Layer        →  models/, core/usecases/
Data Layer          →  database/, services/
```

### Data flow

```
User Gesture
  └─► Widget (View)
        └─► Provider (ViewModel)  [ChangeNotifier]
              └─► UseCase
                    └─► Repository (interface)
                          └─► DAO / Service (data source)
```

---

## Project Structure

```
lib/
├── core/
│   ├── errors/          # AppException hierarchy + Result<T> type
│   └── usecases/        # Abstract UseCase base classes
│
├── models/              # Pure domain models (FolderModel, NotebookModel)
│
├── database/
│   └── database_helper.dart   # SQLite init, migrations, WAL mode
│
├── services/
│   └── settings_service.dart  # SharedPreferences wrapper
│
├── providers/
│   ├── home_provider.dart     # HomeScreen ViewModel
│   └── settings_provider.dart # Settings ViewModel
│
├── screens/
│   ├── home/            # HomeScreen (two-panel layout)
│   └── splash/          # SplashScreen
│
├── widgets/
│   ├── common/          # InkLogo, InkSearchField, InkEmptyState, ...
│   └── sidebar/         # AppSidebar, folder/notebook tiles
│
├── themes/
│   ├── app_colors.dart      # Full colour palette
│   ├── app_text_styles.dart # Typography (DM Serif Display + Inter)
│   └── app_theme.dart       # Material 3 ThemeData
│
├── utils/
│   ├── responsive_utils.dart  # Breakpoints, ScreenSize enum, extensions
│   └── extensions.dart        # BuildContext, String, DateTime helpers
│
├── constants/
│   ├── app_constants.dart  # Spacings, breakpoints, durations, keys
│   └── app_strings.dart    # UI copy strings
│
├── routes/
│   ├── app_routes.dart    # Route path constants
│   └── app_router.dart    # GoRouter configuration
│
└── main.dart              # Entry point, DI bootstrap
```

---

## Getting Started

```bash
# Install dependencies
flutter pub get

# Run on a connected tablet / emulator
flutter run

# Analyse code
flutter analyze

# Run tests
flutter test
```

---

## Design System

| Token         | Value                        |
|---------------|------------------------------|
| Primary       | `#3D3B8E` Ink Indigo         |
| Background    | `#F8F6F1` Warm Paper         |
| Sidebar       | `#F2EFE9` Warm Grey          |
| Display font  | DM Serif Display             |
| Body/UI font  | Inter                        |
| Grid          | 8-pt spacing scale           |
| Breakpoints   | Phone < 768 dp, Tablet 768–1099 dp, Desktop ≥ 1100 dp |

---

## Sprint Roadmap

| Sprint | Scope |
|--------|-------|
| ✅ 1   | Architecture, theme, navigation, empty home screen |
| 2      | Folder & Notebook CRUD (SQLite + Repositories)    |
| 3      | Notebook canvas — text writing                    |
| 4      | Drawing / inking engine                           |
| 5      | Search, tags, PDF export                          |
| 6      | Dark mode, settings screen                        |
