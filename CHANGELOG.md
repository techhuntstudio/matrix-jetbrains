<!-- Keep a Changelog guide -> https://keepachangelog.com -->

# matrix-jetbrains Changelog

## [Unreleased]

## 1.0.0 - 2026-12-28

### Added

- ANSI console and terminal color palette, so the run console no longer falls back to Darcula colors
- Plugin icon

### Changed

- Primary buttons, counters and the plugin "Update" button use dark text on the green fill (was 1.1:1 contrast, now 10:1)
- Borders, separators and tool window / toolbar / status bar chrome now use a visible border and a second surface color instead of the editor background
- Selection is a soft green tint with light text in trees, lists, dropdowns, tables and the Git log, and in the editor, instead of solid neon green
- Git log commits and tool window tabs share the same translucent hover tint
- Brighter comments and console error text for readability
- File color tags are translucent tints instead of opaque fills
- Fixed dark-on-dark text on regular buttons, toolbar hover icons and editor shortcut hints
- Fixed light text on neon green in Git tool window tabs and several other controls
- The theme no longer forces the "BitstromWera Nerd Font Propo" editor and console font; your IDE font setting is used
- Relaxed the version range for the plugin
- Built and run against IntelliJ IDEA 2026.3.2 (the plugin still supports 2022.3 and later)
- Kotlin updated to 2.5.0 (2.4+ is needed to read the IntelliJ 2026.3 libraries)
- Gradle updated to 9.9.4, with the IntelliJ Platform, Changelog and Kover Gradle plugins and the foojay toolchain resolver bumped to match
- Gradle IntelliJ platform plugin updated to 2.2.0
- Qodana updated to 2024.2.6
- Kover updated to 0.8.3

### Notes

- Attempted to use JTE to generate themes from templates. Turns out that the library brings some dependencies that are not detected by the plugin verifier as unused. Trying to remove some of them results in the verifier not being able to find the classes. So, for now, the plugin will continue to use the hardcoded themes.

## [0.0.8] - 2024-11-23

### Added

- this release was generated using CI/CD

## [0.0.7] - 2024-11-13

### Added

- Plugin Signing and Publish Run Configuration

## [0.0.6] - 2024-11-11

### Added

- Open end support for IntelliJ

## [0.0.5] - 2024-08-19

### Added

- Support for IntelliJ 242.*

## [0.0.4] - 2024-04-01

### Added

- Update build range to support 2023 and 2024

## [0.0.3]

### Added

- Update Supported IDE Version
- Retain Color When Top Bar Is Unfocused
- Debug Window - Change Selected Tab Foreground

## [0.0.2]

### Added

- Initial scaffold created from [IntelliJ Platform Plugin Template](https://github.com/JetBrains/intellij-platform-plugin-template)

[Unreleased]: https://github.com/techhuntstudio/matrix-jetbrains/compare/v0.0.8...HEAD
[0.0.8]: https://github.com/techhuntstudio/matrix-jetbrains/compare/v0.0.7...v0.0.8
[0.0.7]: https://github.com/techhuntstudio/matrix-jetbrains/compare/v0.0.6...v0.0.7
[0.0.6]: https://github.com/techhuntstudio/matrix-jetbrains/compare/v0.0.5...v0.0.6
[0.0.5]: https://github.com/techhuntstudio/matrix-jetbrains/compare/v0.0.4...v0.0.5
[0.0.4]: https://github.com/techhuntstudio/matrix-jetbrains/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/techhuntstudio/matrix-jetbrains/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/techhuntstudio/matrix-jetbrains/commits/v0.0.2
