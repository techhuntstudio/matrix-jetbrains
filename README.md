# matrix-jetbrains

![Build](https://github.com/techhuntstudio/matrix-jetbrains/workflows/Build/badge.svg)
[![Version](https://img.shields.io/jetbrains/plugin/v/23426-matrix.svg)](https://plugins.jetbrains.com/plugin/23426-matrix)
[![Downloads](https://img.shields.io/jetbrains/plugin/d/23426-matrix.svg)](https://plugins.jetbrains.com/plugin/23426-matrix)
![Repo Size](https://img.shields.io/github/repo-size/techhuntstudio/matrix-jetbrains)
[![Static Badge](https://img.shields.io/badge/--FFDD04?style=flat&logo=buymeacoffee&logoColor=222222&label=Buy%20Me%20A%20Coffee%20&labelColor=FFDD04&color=FFDD04&link=https%3A%2F%2Fbuymeacoffee.com%2Fbogdan23a)](https://buymeacoffee.com/bogdan23a)


<!-- Plugin description -->
**Matrix** is a dark theme with neon green accents, for people who like their IDE to look like a terminal from a 90s hacker movie.

- **Dark, with green where it counts.** Buttons, counters and highlights get the glow. Everything else stays out of your way.
- **Readable.** Text on the green fill is dark, selections are a soft tint instead of solid neon, and comments and console errors are bright enough to actually read.
- **Covers the whole IDE.** Editor, tool windows, trees, tables, Git log, run console and terminal (with a proper ANSI palette) all follow the same look.
- **Doesn't touch your font.** It uses whatever editor and console font you've set.
- **Works on 2022.3 and later.**
<!-- Plugin description end -->

This specific section is a source for the [plugin.xml](/src/main/resources/META-INF/plugin.xml) file which will be extracted by the [Gradle](/build.gradle.kts) during the build process.

## Installation

- Using the IDE built-in plugin system:
  
  <kbd>Settings/Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>Marketplace</kbd> > <kbd>Search for "matrix"</kbd> >
  <kbd>Install</kbd>
  
- Manually:

  Download the [latest release](https://github.com/techhuntstudio/matrix-jetbrains/releases/latest) and install it manually using
  <kbd>Settings/Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>⚙️</kbd> > <kbd>Install plugin from disk...</kbd>

## Deploy

Releases go out through GitHub Actions:

1. Set `pluginVersion` in `gradle.properties` and put the release notes under `[Unreleased]` in `CHANGELOG.md`.
2. Push to `main`. The **Build** workflow runs the tests and the plugin verifier, then creates a draft release.
3. Check the draft on the GitHub releases page and publish it.
4. Publishing triggers the **Release** workflow. It signs the plugin, uploads it to the JetBrains Marketplace, attaches the zip to the GitHub release and opens a PR that moves the notes out of `[Unreleased]`. Merge that PR.

The Release workflow needs these repository secrets: `PUBLISH_TOKEN`, `CERTIFICATE_CHAIN`, `PRIVATE_KEY` and `PRIVATE_KEY_PASSWORD`.

To publish by hand instead, run `./gradlew buildPlugin` and upload `build/distributions/*.zip` on the Marketplace plugin page.

---
Plugin based on the [IntelliJ Platform Plugin Template][template].

[template]: https://github.com/JetBrains/intellij-platform-plugin-template
[docs:plugin-description]: https://plugins.jetbrains.com/docs/intellij/plugin-user-experience.html#plugin-description-and-presentation
