# Changelog

All notable changes to AI Fuel Bar are listed here, newest first.
Versions follow MAJOR.MINOR.PATCH.

## Unreleased

## 0.1.0 — 2026-12-11

### Added
- First version of AI Fuel Bar: Claude session (5-hour) and weekly usage in the
  Mac menu bar, color-coded icon, usage notifications, Cmd+U shortcut.
- Update check reads this repo's `latest.json`.
- Build and DMG scripts sign ad-hoc by default; set `DEVELOPER_ID` to use an
  Apple Developer ID.

### Known issues
- The session cookie is stored in UserDefaults, not the Keychain.
