# Automation Guide

Maximize your convenience by automating the start and connection process.

## 1. Using Wireless Helper (Easiest)

The simplest way to automate the connection is using our companion app:
**[Wireless Helper](https://github.com/andreknieriem/wireless-helper)**

1.  Select your Car's Bluetooth device in the app.
2.  Set Auto-Start to **"On Bluetooth Connection"**.
3.  The app will automatically wake up and trigger Android Auto as soon as your phone connects to your car.

## 2. Headless Operation (Helper Mode)

If you use **Wireless Mode: Helper Mode** (Settings -> General), Open Headunit runs a background service on the tablet.
*   The service listens for connection requests from your phone.
*   Once a request is received, the app pops up automatically.
*   **Tip:** Whitelist Open Headunit in your tablet's "Battery Optimization" or "Auto-Start" settings.

## 3. Power Users: Tasker / MacroDroid / App Shortcuts

You can trigger actions using Android Intents or the new App Shortcuts (v1.15.0+).

### App Shortcuts (Easiest for Samsung Modes & Routines)
Open Headunit supports static shortcuts that are automatically detected by system automation tools:
*   **Connect:** Automatically connects to the last known device.
*   **Disconnect:** Safely ends the current session.
*   **Exit App:** Safely ends the session, stops all background services, and completely closes the app.
*   **Mode: Day / Night / Auto:** Directly controls the display theme.

## 3. Broadcast Intents (v3.4.0+ Recommended)

Starting with **v3.4.0**, Open Headunit provides a dedicated **Broadcast Receiver** (`AutomationReceiver`). Sending commands as a broadcast eliminates background activity start restrictions on Android 10+ and allows automation apps like **Tasker** and **MacroDroid** to operate without needing the "Display over other apps" permission.

- **Package:** `com.andrerinas.headunitrevived`
- **Receiver Class:** `com.andrerinas.openheadunit.automation.AutomationReceiver`
- **Action Prefix:** `com.andrerinas.openheadunit.` (legacy prefix `com.andrerinas.headunitrevived.` is also supported as an alias)

### Available Actions

| Action (`com.andrerinas.openheadunit.`) | Extras | Description |
| :--- | :--- | :--- |
| `ACTION_CONNECT` | `ip` (String, optional), `no_ui` (Boolean) | Connects to Android Auto. If `ip` is specified, opens session to head unit server on port 5277. Without `ip`, checks USB. |
| `ACTION_DISCONNECT` | | Safely ends the active projection session. |
| `ACTION_START_SELF_MODE` | `no_ui` (Boolean) | Starts Self-Mode (projects device onto itself). |
| `ACTION_STOP_SERVICE` | | Ends session and stops all background services. `ACTION_EXIT` is an accepted alias. |
| `ACTION_SET_NIGHT_MODE` | `state` (`day`, `night`, or `auto`) | Directly switches UI theme. |
| `ACTION_QUERY_STATE` | | Queries current projection state (returns JSON via ordered broadcast reply). |
| `ACTION_START_WIRELESS` | | Arms the configured wireless mode. |
| `ACTION_STOP_WIRELESS` | | Stops wireless listening mode. |
| `ACTION_START_WIRELESS_SCAN` | | Initiates a single wireless network discovery pass. |

> **Note:** Verbs that configure settings remotely require the **"Allow external configuration"** toggle to be enabled in Settings → Developer Diagnostics.

## 4. URI Schemes & Activity Intents

For launcher shortcuts, simple Tasker tasks, or browser links, the standard activity deep-links remain fully supported:

### Useful URIs
| Purpose | URI |
| :--- | :--- |
| **Connect to IP** | `headunit://connect?ip=192.168.x.x` |
| **Connect (Last Device)** | `headunit://connect` |
| **Disconnect Session** | `headunit://disconnect` |
| **Exit App** | `headunit://exit` |
| **Set Night Mode** | `headunit://nightmode?state=day\|night\|auto` |

### ADB Examples

```bash
# Broadcast connect to phone IP
adb shell am broadcast \
  -n com.andrerinas.headunitrevived/com.andrerinas.openheadunit.automation.AutomationReceiver \
  -a com.andrerinas.openheadunit.ACTION_CONNECT \
  --es ip "192.168.1.25"

# Query current connection state
adb shell am broadcast \
  -n com.andrerinas.headunitrevived/com.andrerinas.openheadunit.automation.AutomationReceiver \
  -a com.andrerinas.openheadunit.ACTION_QUERY_STATE

# Set night mode via activity deep-link
adb shell am start -a android.intent.action.VIEW -d "headunit://nightmode?state=night"

# Exit app via deep-link
adb shell am start -a android.intent.action.VIEW -d "headunit://exit"
```