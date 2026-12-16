# masareef · مصاريف

An offline expense tracker for Android and iOS, built with Flutter. Log what you spend in a few taps, see this month's total and how much of your budget is left, and see where the money went by category. Arabic-first and right-to-left, working with no internet.

**Status:** early development, started December 2026. The app shell is in place; the data layer and screens are being built over the next few weeks.

## Build status
- [x] Flutter project and app shell
- [ ] SQLite schema and expense model
- [ ] Add, edit and delete an expense
- [ ] Monthly total and remaining budget
- [ ] Spending-by-category chart
- [ ] Arabic RTL layout and theming

## Stack
- Flutter (Dart), Material 3
- `sqflite` for local storage
- Amounts are stored as integer piasters, never as floating point: 12.50 EGP is stored as `1250`. Totals stay exact, and the value is divided by 100 only for display.

## Run it

```bash
flutter pub get
flutter run
```

## Screenshots
_To be added once the first build runs._

## Demo
_To be added once the first build runs._
