# Wireless Android Auto

HeadUnit Revived allows you to connect your phone wirelessly via WiFi. In addition to standard network connections, the app now supports **Wi-Fi Direct (P2P)** for a seamless experience without needing a shared hotspot.

## Prerequisites

*   **Phone:** Android 10 or higher with Android Auto installed.
*   **Head Unit (Tablet):** Android 4.1+ device with WiFi.
*   **Network Options:**
    *   **Wi-Fi Direct (P2P):** (v2.0.0+) Best for stability. No hotspot required.
    *   **Shared WiFi:** Both devices connected to the same external router or mobile hotspot.

## Connection Modes

### 1. Helper Mode (Recommended)
This is the most reliable way to connect. It uses the **Wireless Helper** app on your phone to trigger the connection.

*   **[Wireless Helper](https://github.com/andreknieriem/wireless-helper)** 
    *   **Multi-Auto Support (v1.5.0):** Add multiple WiFi SSIDs and multiple P2P device names.
    *   **Hybrid Trigger:** Reliable launch even on Gearhead 16.4+ (Android 14/15).
    *   **Zero-Config:** Automatically finds the headunit via NSD or P2P.

**How to setup:**
1.  **Head Unit:** Set **Wireless Mode** to **Helper Mode** in Settings.
2.  **Phone:** Open Wireless Helper, select your connection mode (Wi-Fi Direct is recommended), and start the service.
3.  **Result:** The phone finds the tablet and launches Android Auto automatically.

### 2. Auto-Scan Mode
The Headunit actively scans your network for phones running the native "Headunit Server".

1.  **Phone:** Start the "Headunit Server" in Android Auto Developer Settings.
2.  **Head Unit:** Set **Wireless Mode** to **Auto-Scan Mode**.
3.  **Result:** Automatic connection as soon as both devices are on the same network.

### 3. Manual Mode
Classic manual connection. Tap the **WiFi** button on the dashboard, then click **Scan** or enter the phone's IP manually.

---

## Technical Details: Android Auto Developer Mode
To use **Auto-Scan** or **Manual Mode**, you must enable the native server:

1.  **Enable Developer Mode:** Tap "Version" in Android Auto settings 10 times.
2.  **Start Server:** Tap the three-dot menu (top right) and select **Start Headunit Server**.

**Note:** This method is often blocked by mobile hotspots. Use **Helper Mode** if you experience connection issues.

## Wi-Fi Direct (P2P) Setup
1.  In HURev Settings, ensure **Wireless Mode** is set to **Helper Mode**.
2.  In **Wireless Helper** on your phone, set the mode to **Wi-Fi Direct**.
3.  (v1.5.0+) You can now enter multiple target names if you use different tablets. The default is `HURev`.
4.  **(v3.1.1+) Static BSSID (Optional):** If your phone fails to auto-detect the tablet due to Android 12+ MAC address restrictions, you can manually find your tablet's P2P BSSID (MAC Address) and enter it in Headunit Revived Settings under **Static BSSID**:

### How to Find the Tablet's P2P BSSID (MAC Address) Manually

*   **Method 1: Using a Wi-Fi Scanner App (Easiest)**
    1. Start the Wi-Fi Direct group on your tablet.
    2. Install a free Wi-Fi Analyzer/Scanner app (such as *WiFi Analyzer* by farproc) on your **phone**.
    3. Run a scan in the app.
    4. Locate the network starting with `DIRECT-` (e.g., `DIRECT-xx-HURev`). The app will display its BSSID (MAC address) right next to the SSID.

*   **Method 2: From Phone Wi-Fi Connection Details**
    1. Manually connect your phone to the tablet's Wi-Fi Direct group once.
    2. On your phone, go to **Settings -> Network & Internet -> Wi-Fi**.
    3. Tap the settings gear/info icon next to the connected `DIRECT-` network.
    4. Look for the **BSSID** or **Access Point MAC address** entry.

*   **Method 3: Using ADB (For Developers / Power Users)**
    1. Connect the tablet to a computer via USB and enable USB Debugging.
    2. Open a terminal/command prompt and run:
       ```bash
       adb shell ip link
       ```
    3. Locate the interface named `p2p0` or `p2p-p2p0-0`.
    4. The MAC address listed next to `link/ether` (e.g., `ee:2b:eb:74:e1:ec`) is your P2P BSSID.

## Troubleshooting

*   **H.265 Artifacts:** Update to **v2.1.0** for optimized 4MB buffers and NAL parsing.
*   **Connection Drops:** Ensure you are using **5GHz WiFi** for high-bitrate streams.
*   **Audio Issues:** Ensure **Audio Sink** is enabled in Settings if you want sound on the tablet.
