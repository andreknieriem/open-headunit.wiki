# Changelog

## v.1.15.1
- **Auto-Optimization Wizard:** New setup wizard that scans your hardware and display to recommend the best Resolution, DPI, and Codec settings.
- **Self Mode Offline Fix:** Fixed an issue preventing Self Mode from starting when no active WiFi or data connection was present.
- **Improved Audio Routing:** Enhanced the reliability of audio switching to the headunit by initializing the MediaSession earlier.
- **GPS Speed Fix:** Fixed a bug where navigation apps would show double the actual speed due to an incorrect unit conversion.
- **UI & UX Improvements:** 
    - Used Constraints Barriers to fix button alignment on the home screen for multi-line labels.
    - Improved settings readability on small screens.
    - Standardized numeric input dialogs (DPI, Thresholds) with consistent styling and padding.

## v.1.15.0
- **Auto-Connect Priority:** Redesigned connection logic with reorderable priorities via drag-and-drop.
- **USB Stability Tools:** Added a dedicated USB stability check and configurable timeout (default 10s).
- **Max Reconnect Attempts:** Configure how many times the app should automatically try to restart a failed session (1 to 10 attempts).
- **Automation & App Shortcuts:** Added native support for App Shortcuts (Connect, Disconnect, Night Mode).
- **BMW & System Integration:** Registered as a system navigation provider (`category: maps`) for better vehicle integration.
- **Improved Stability:** Refactored internal data handling to prevent rare freezes.
- **Localization:** Synchronized and updated all translations.
- **Enhanced Compatibility:** Marked GPS, Microphone, and Bluetooth hardware as optional in the manifest.
