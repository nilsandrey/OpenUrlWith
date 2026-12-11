# Release Notes

## 1.4.1 - 2026-12-11

- Removed the transitional "Upgrading From OpenWith Tool" section from the README; the upgrade guidance below is now kept here in the release notes instead.
- Upgrading from OpenWith Tool: PorDonde stores its settings in `%APPDATA%\PorDonde` instead of the old `%APPDATA%\OpenWithTool` folder, and registers itself under the new name. To keep your existing settings, remembered-site rules, and browser cache, copy the old folder's contents over with this PowerShell command before or after installing PorDonde:

  ```powershell
  New-Item -ItemType Directory -Force "$env:APPDATA\PorDonde" | Out-Null; Copy-Item "$env:APPDATA\OpenWithTool\*" "$env:APPDATA\PorDonde" -Recurse -Force
  ```

  Then register PorDonde from its Settings page and choose PorDonde for the HTTP and HTTPS associations in Windows **Default apps**. Once everything works, the old `%APPDATA%\OpenWithTool` folder can be deleted.

## 1.4.0 - 2026-12-11

- Renamed the app from OpenWith Tool to PorDonde ("which way?" in Spanish), to avoid confusion with Windows' own native "Open with" tool, OpenWith. The executable, package, browser registration, and settings folder now use the PorDonde name.
- Existing users: copy your settings and rules from the old folder with this PowerShell command, then register PorDonde and re-pick it in Windows Default apps:

  ```powershell
  New-Item -ItemType Directory -Force "$env:APPDATA\PorDonde" | Out-Null; Copy-Item "$env:APPDATA\OpenWithTool\*" "$env:APPDATA\PorDonde" -Recurse -Force
  ```

## 1.3.0 - 2026-07-31

- Migrated the desktop interface from WPF to WinUI 3 and the Windows App SDK.
- Added Fluent title bars, Mica surfaces, accessible controls, browser icons, and modern settings and remembered-site views.
- Added packaged MSIX build and launch tooling for x64 and ARM64.
- Added elevation-backed browser registration and complete cleanup during unregistration.
- Preserved URL activation, remembered-site prelaunch, and non-interactive registration commands with clean process shutdown.
- Fixed the Settings visibility preference and Save action behavior.
- Reorganized the main window into compact browser, site-rule, status, and action rows with footer Settings and heading-level Refresh commands.
- Replaced the template package artwork with a complete OpenWith Tool logo and multi-resolution Windows icon set.

## 1.2.0 - 2026-06-28

- Added a focused browser view that remembers a preferred browser and shows its profiles as horizontal icon buttons.
- Added an Other browser action to return from the focused profile picker to the full browser list.
- Fixed focused profile selection so the first profile can be selected again after switching to another profile.
- Added release/versioning guidance for future agent changes.

## 1.1.0 - 2026-06-27

- Remember exact URLs, domains, or paths and automatically open matching links in a chosen browser and profile.
- Added Sites settings for managing remembered browser rules.

## 1.0.1 - 2026-06-05

- Profile dropdowns replaced with radio choices.
- Browser duplicates merged.
- Recursive self-launch entry hidden.
- Chromium profile names improved.
- Draft prompt files ignored.
- Agent guidance added.

## 1.0.0 - 2025-09-12

- Initial WPF browser selector.
- Settings window added.
- Browser detection and launch services added.
- Windows registration resources added.
- Build scripts and solution setup added.
