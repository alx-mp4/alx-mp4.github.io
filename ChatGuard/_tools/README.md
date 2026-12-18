# Maintaining the ChatGuard guide

The pages in `ChatGuard/` describe the latest published release. Keep release announcements and migration notes on the [releases page](https://github.com/alx-mp4/ChatGuard/releases). The website serves the checked-in HTML, CSS, JavaScript and images directly. GitHub Pages skips this `_tools` folder.

## Update the guide

1. Use a ChatGuard checkout at the release you are documenting. Keep the two repositories next to each other, or pass `-PpluginDir=/path/to/ChatGuard`.
2. Edit feature pages in `ChatGuard/` and their order in `index.html`. Edit the configuration examples in `_tools/configuration.md`. The plugin README uses the banner, guide button and sticker from the website's `assets/` directory.
3. From the **plugin** checkout, run the following with JDK 8. Use `./gradlew` on macOS and Linux.

```powershell
.\gradlew.bat build
.\gradlew.bat -p ../alx-mp4.github.io/ChatGuard/_tools indexGuide check guideHtml
```

The second command refreshes search, the configuration reference, the version sticker and links to tagged source files. It checks the examples against the plugin JAR, including default settings, aliases and permissions. Review the current behavior and screenshots when a feature changes.

Open `ChatGuard/index.html` to preview the site. Include updated pages, generated files and any new images in the website commit. The optional self-contained guide is written to `_tools/build/ChatGuard-Guide.html` and stays outside Git.
