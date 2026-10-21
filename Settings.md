# Application Settings

Every configuration option in Open Headunit, in the order the app presents them. This page
describes **v3.5.0**.

The `Since` column is the release an option first shipped in. If an option below is missing from
your build, check that column first.

## Before you start: what decides which options you see

Three things hide options, and all three catch people out.

**Basic and Advanced tabs.** The Settings screen opens on **Basic**, which shows a curated subset.
Most of what follows is on **Advanced**. Every table below marks which tab a row appears on. The
search box at the top searches both tabs at once.

**Connection mode.** *Settings, General, Connection mode* is a multi-select of USB, WiFi and Self
Mode. It hides whole categories of settings you have said you do not use:

* the entire **Wireless Connection** category needs WiFi selected
* **Use Native USB Driver** and the USB auto-start rows need USB
* **Stay in Android Auto during calls** needs Self Mode
* **Gps for navigation** is hidden when Self Mode is the only mode selected

Selecting nothing means everything is shown.

**Mode-conditional wireless rows.** Under Wireless Connection, most rows only exist for one
wireless mode, and several only for one network transport within that mode. The tables below say
which.

## Saving

Screens do not all behave the same way, and this surprises people.

* **Save button:** Settings (main), Dark Mode, Auto-start, Auto-Connect, Vehicle information,
  Audio Streams, Microphone, Pixel density. Nothing is written until you press Save.
* **Applied immediately, no Save button:** Loading screen, Customization, Locations, Quick
  Settings.
* **Applied immediately even though the screen has a Save button:** on the main Settings screen,
  Connection mode, Screen mode, Screen orientation, Custom Insets, UI Scale, Keep the same WiFi
  Direct network, New WiFi Direct network identity, Leave this unit's WiFi network while
  connecting, Keep the offline VPN up while connected, Lower video on a 2.4 GHz-only radio,
  Request decoder low-latency mode, and every row in the Debug category.

The button reads **Save (Reconnect needed)** instead of **Save** when a change cannot take effect
until the projection session restarts.

## A note on the home screen banner

When a connection attempt fails for a reason the app can name (a masked BSSID, a hotspot it cannot
read, a P2P stack another app keeps cycling, a link too slow to carry video), the home screen shows
a banner explaining it. The banner is the only place those verdicts appear. It clears itself when
the condition goes away, and it is not a setting.

---

# Settings (main screen)

## General

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Auto-Optimize Settings | 1.15.1 | Basic | always | — | Runs the system check and recommends a resolution, DPI and video codec for your hardware. Start here for a black screen or wrongly sized UI. |
| Permissions | 3.2.0 | Advanced | always | — | Opens the permissions checklist. See its own section below. |
| Connection mode | 3.2.0 | Basic | always | All | Multi-select of USB, WiFi, Self Mode. Controls which categories the rest of Settings shows. |
| App Language | 1.13.3 | Basic | always | System Default | UI language. Applied immediately. |
| Check for updates | 3.5.0 | Basic | always | — | Checks on-demand whether a newer version of Open Headunit is available on GitHub and allows downloading/installing the release APK. |
| Vehicle information | 2.1.1 | Advanced | always | — | Opens the vehicle identity screen. See its own section below. |
| UI Scale | 2.3.0 | Basic | always | 100% | Scales menus, dialogs, and text across the application, 100 to 150 percent. Moved to *Theming > Customization* in 3.4.0. |
| Show Toast Messages | 3.2.0 | Advanced | always | On | Status popups on connect, disconnect and mode switching. |
| Use Native USB Driver | 3.1.0 | Advanced | Android 5.0+, USB mode | Off | Uses libusb for the USB data path instead of Android's USB accessory stack. Fixes instability and random disconnects on some units and cables. Note it still opens the device through Android, so permissions and enumeration are unchanged. |

## Wireless Connection

Hidden entirely unless WiFi is one of your connection modes.

An informational banner at the top of this category warns that wireless Android Auto on a
2.4 GHz-only device leads to lag, stutter and disconnects.

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Wireless Mode | 2.2.0 | Basic | always | **Native** | Wireless Helper, Native, or Headunit Server. Each opens a different block of settings below. |

Choosing **Native** asks for the Bluetooth permission if it is not already granted, and refuses on
units whose Bluetooth lives on a separate module Android cannot reach. See *Ignore the Bluetooth
compatibility check* below if you believe that check is wrong about your unit.

### Wireless Mode: Wireless Helper

The companion Wireless Helper app on the phone triggers the connection. This path is now
deprecated: Native is the mode the app ships with, and Helper is kept for units where Native cannot
work.

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Helper Connection Strategy | 2.2.0 | Advanced | Helper mode | Google Nearby (Beta) | How the phone and head unit find each other. |
| Auto-Enable Hotspot | 2.1.1 | Advanced | strategy is Headunit Hotspot | Off | Starts this device's hotspot automatically. Needs the Modify system settings permission, and does not work on every device. |
| Hotspot band | 3.3.0 | Basic | strategy is Headunit Hotspot | Auto | See the hotspot rows under Native below. |
| 5 GHz channel | 3.3.1 | Basic | Headunit Hotspot, band is not 2.4 GHz only | Automatic | See the hotspot rows under Native below. |
| Wait for WiFi before WiFi Direct | 2.2.0 | Advanced | strategy is WiFi Direct | Off | On boot, waits for this unit's own WiFi to associate before starting the P2P group. |
| WiFi wait timeout | 2.2.0 | Advanced | previous row is on | 10 s | How long to wait, 5 to 30 seconds. |

Helper strategies: Common Wifi (NSD), WiFi Direct (P2P), Google Nearby (Beta), Phone Hotspot
(Host), Headunit Hotspot (Passive).

### Wireless Mode: Native

Implements the wireless Android Auto protocol directly, so the phone finds this unit in its own
Android Auto settings with no companion app. This is the default mode.

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Network transport | 3.2.2 | Basic | Native mode | WiFi Direct | Whether the phone joins a WiFi Direct group this unit creates, or this unit's own hotspot. |

#### Network transport: Hotspot

The phone joins this device's hotspot rather than a WiFi Direct group. Switch the hotspot on before
connecting.

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Auto-Enable Hotspot | 2.1.1 | Advanced | Hotspot transport | Off | Starts the hotspot automatically. Asks for the Modify system settings permission, then warns that it is experimental. Many head units refuse the call. |
| Hotspot band | 3.3.0 | Basic | Hotspot transport | Auto | Auto asks for 5 GHz and falls back to 2.4 GHz. 2.4 GHz is reliable up to 720p, so pick 5 GHz only above that. |
| 5 GHz channel | 3.3.1 | Basic | band is not 2.4 GHz only | Automatic | Pins the channel instead of letting the driver pick. Automatic, 36, 40, 44, 48, or 149. Replaces the 3.2.6 "P2P Legacy 5 GHz Upper Band" toggle, whose value became channel 149. |
| Hotspot name (manual) | 3.0.0 | Basic | Hotspot transport | Auto | Only needed where Android refuses to report the hotspot's own name. Leave blank to read it automatically. |
| Hotspot password (manual) | 3.0.0 | Basic | Hotspot transport | Auto | Same, for the passphrase. |
| Hotspot network interface | 3.2.2 | Basic | Hotspot transport | Auto | Which interface hosts the AP. Leave blank to work it out. Common names are ap0, wlan0, wlan1, wlan2, softap0, ra0. |
| Set up by QR code | 3.3.1 | Advanced | Hotspot transport | — | Shows a code carrying this unit's wireless details for the phone to scan. **Currently does nothing on the phone side, through no fault of the head unit. See below.** |

**About the QR code.** The code Open Headunit draws is correct and the phone resolves it, but
Android Auto rejects it before it reads the code's contents, because the feature is switched off in
Android Auto itself. Measured on Android Auto 17.5 (Gearhead 17.5.663204, Android 15): the phone
shows **"Can't connect with Wi-Fi. Your phone doesn't support Wi-Fi connections. Try connecting
with Bluetooth or a USB cable"** and records nothing. That same message also covers an Android 11
minimum check, and it never means the code was unreadable, which is a different message ("There was
a problem reading the QR code"). Until Google enables it, set the connection up from Android Auto's
own wireless settings on the phone. The option is here for when they do.

#### Network transport: WiFi Direct

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| WiFi Direct band | 3.3.0 | Basic | WiFi Direct transport | Auto | Auto asks for 5 GHz and falls back to 2.4 GHz, and on Android 9 and older asks for a 5 GHz channel first. |
| 5 GHz channel | 3.3.1 | Basic | band is not 2.4 GHz only | Automatic | As above. Automatic, 36, 40, 44, 48, 149. |
| Keep the same WiFi Direct network | 3.3.1 | Advanced | WiFi Direct transport | **On** | Asks for the group with the same name and password every time, so the phone can rejoin a network it already knows instead of treating each session as a first-time setup. |
| WiFi Direct name and password | 3.5.0 | Advanced | WiFi Direct transport | Chosen by app | Customize the network name and passphrase used for the WiFi Direct group on Android 10+ (API 29+). Changing the password rotates the SSID automatically. |
| Details of the network your phone is offered | 3.5.0 | Advanced | WiFi Direct transport | — | Displays the active network name, password, and BSSID MAC address offered to the phone, with one-tap clipboard copy and diagnostic hints. |
| Static BSSID (WiFi Direct) | 3.5.0 | Advanced | WiFi Direct transport | Auto | Sets the Wi-Fi Direct interface MAC address (BSSID) by hand when system permissions mask it. Separated from Hotspot BSSID. |
| New WiFi Direct network identity | 3.3.1 | Advanced | previous row is on | Chosen at the next connection | Rotates the kept name and password together. Use it if the phone has a stale profile for this unit. Never change one without the other: a same-name, different-password network is the one combination that breaks a phone's saved profile. |
| Leave this unit's WiFi network while connecting | 3.3.1 | Advanced | Android 14 or older, WiFi Direct transport | Off | Disconnects this head unit from its own WiFi just before the group is created, for radios that cannot hold both at once. Needs the "display over other apps" permission on this Android version, and is greyed out until you grant it. |

#### The rest of Native mode

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Bluetooth Adapter | 2.3.1 | Advanced | Native mode | bluetooth_manager | Which Bluetooth controller to use for the handshake. Only matters on dual-Bluetooth head units, which have to be told apart by system service name because their MAC addresses are masked. |
| Ignore the Bluetooth compatibility check | 3.3.1 | Advanced | only on units that look like they have an external Bluetooth module | Off | This unit looks like it keeps Bluetooth on a separate module Android cannot reach, so wireless Android Auto is switched off automatically. Turn this on only if you think that is wrong. Where the check is right, the connection fails silently and the log looks healthy. |
| External Bluetooth Transport (ZBT) | 3.4.0 | Advanced | unit has an external Bluetooth module | Off | Carries the Native AA Bluetooth handshake directly over this unit's own Bluetooth module via the vendor daemon instead of android.bluetooth. |
| Connect through FYT external Bluetooth module | 3.5.0 | Advanced | unit has an external Bluetooth module | Off | Experimental. For FYT units (e.g. DUDUAUTO on DUDUOS) whose phone pairs for calls with a separate Bluetooth module. Carries the wireless handshake over `/dev/auto_serial`. Requires disabling stock Car Link (`pm disable-user com.syu.carlink`). |
| Re-measure the Bluetooth wake | 3.5.0 | Advanced | Native mode | — | Re-evaluates whether cycling this unit's Bluetooth hands-free link to wake Android Auto is safe or destructive, unblocking auto-wake if it was held back. |
| Keep the phone's Media audio on over USB | 3.5.0 | Advanced | USB mode | Off | Prevents Android Auto from disabling the phone's Bluetooth Media audio for this head unit during a USB session. |
| Keep the offline VPN up while connected | 3.3.0 | Advanced | GitHub build only | Off | Brings this app's offline VPN up for a Native wireless session, so Android does not route projection traffic over mobile data. Enabling it raises the system VPN consent dialog. Released automatically once the session is up. |

### Wireless Mode: Headunit Server

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Server Mode | 1.12.0 | Advanced | Headunit Server mode | — | **Manual:** you start the server on the phone yourself, from Android Auto's developer settings, "Start head unit server". **Auto:** this unit searches the network for a phone already running one, on port 5277. |
| Auto-Enable Hotspot | 2.1.1 | Advanced | Server Mode is Auto | Off | Starts this device's hotspot while searching. Experimental. |

### Applies to more than one mode

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Static BSSID (MAC Address) | 3.1.1 | Advanced | Native mode, or Helper with the WiFi Direct strategy | Auto | The unit's own WiFi Direct MAC, typed by hand. Only needed where nothing on this device reports one; the log names every source that was asked. A masked address makes the phone reject the credentials. |
| Bluetooth address | 1.0.0 | Advanced | WiFi category shown | Not Set | This head unit's own Bluetooth address, which the phone uses to recognise it. Made editable again in 3.3.1 for units where Android returns a masked address. |
| Driver Selection | 3.4.0 | Basic | Native mode | Auto | How to pick a driver when several paired phones are in the vehicle: **Auto** connects to the preferred or last-connected phone after a countdown, **Always Ask** shows a picker dialog, **Disabled** connects to whichever phone responds first. |
| Auto-Connect Countdown | 3.4.0 | Advanced | Driver Selection is Auto | 5 s | Countdown before auto-connecting (3 to 15 seconds). |
| Preferred Phone | 3.4.0 | Advanced | Driver Selection is not Disabled | None | Pick the default primary phone from paired devices. |

## Automation

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Auto-start settings | 2.1.0 | Basic | always | — | Opens the auto-start screen. See its own section below. |
| Auto-Connect Settings | 1.15.0 | Basic | always | — | Opens the auto-connect screen. See its own section below. |
| Close app on disconnect | 2.1.0 | Advanced | always | Off | Closes the app and its foreground service when Android Auto disconnects, so nothing drains the battery afterwards. Warns you if it conflicts with an auto-start or auto-connect option you have enabled. |
| Stay in Android Auto during calls | 3.3.0 | Advanced | Self Mode selected | On | Self Mode only. Brings the projection back over the phone's own call screen when a call starts. |
| OEM App Management | 3.4.0 | Advanced | always | — | Opens the OEM app manager to detect, disable, restore, or automatically close/kill conflicting vendor projection apps (Zlink, AutoKit, SpeedPlay, Carlink) on start via Root or an internal ADB server. |

## Navigation

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Gps for navigation | 1.0.0 | Basic | not Self-Mode-only | On | Sends this device's GPS fixes to the phone, which improves accuracy in a metal-roofed car and saves phone battery. |
| Navigation notifications | 2.0.1 | Advanced | always | Off | Posts turn-by-turn directions and the current street as Android notifications. Intended for debugging. |
| Disable Video-Lock (Fake Speed) | 2.2.0 | Advanced | always | On | Reports a constant low speed to the phone so video apps do not lock themselves while driving. Use with caution. |

Open Headunit also registers itself as a system navigation provider, which lets vehicle systems
that look for one (BMW iDrive and similar) pick up directions for an instrument cluster or HUD.
That is not a setting; it is always on.

## Graphic

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Resolution | 1.0.0 | Basic | always | Auto | What this unit asks the phone to send. Choosing higher than your panel, or 1440p and above, raises a confirmation offering the recommended value instead. |
| Pixel density (DPI) | 1.3.0 | Basic | always | Auto | Opens the DPI screen. See its own section below. |
| Pixel aspect ratio | 3.2.0 | Advanced | always | 10000 | Correction for non-square pixels, times 10000, so 10000 means square. Fixes stretching on ultrawide and panoramic automotive panels. |
| Custom Insets (Margins) | 1.13.0 | Advanced | always | 0, 0, 0, 0 | Left, top, right and bottom margins in pixels, with a live preview. Essential on units whose system bars sit over the app's own buttons. The plus and minus buttons step by 10 and stop at 0; a typed value is taken as it is, with no upper limit. Applied immediately. |
| Screen mode | 1.3.0 | Basic | always | Immersive (Overlay Notch) | Which system bars are visible. Applied immediately. |
| View mode | 1.2.0 | Basic | always | **TextureView** | Which rendering backend draws the projection. |
| Screen orientation | 1.10.2 | Basic | always | System Default | Forces an orientation. Applied immediately. |
| Video fit | 3.4.0 | Basic | always | Stretch to fill | How the negotiated video is fitted into the display: **Stretch to fill** (fills screen, may distort), **Fit with bars** (preserves aspect ratio, adds letterbox/pillarbox bars), or **Fill by cropping** (fills screen without distortion, crops outer overflow). Replaces the old binary "Stretch to fill screen" toggle. |
| Ultrawide display optimization | 3.4.0 | Advanced | always | On | Native dynamic scaling for ultra-wide panoramic automotive screens (e.g. 1920x720, 1440x720, 1780x720). Open Headunit communicates the display's exact pixel aspect ratio (`pixelAspectRatioE4`) to Android Auto, eliminating vertical 1.5x stretching, truncated sidebars, and misaligned touch input. |
| HUD Mode (Horizontal Flip) | 3.2.0 | Advanced | always | Off | Mirrors the picture horizontally for windshield reflection. Requires TextureView or GLES20; it does not work with SurfaceView. |
| Experimental touch alignment fix | 3.2.0 | Advanced | always | Off | Maps touches against the measured projection overlay rather than its declared size. Try it if small Android Auto controls feel shifted on a letterboxed or ultrawide screen. |
| Forced Scale (Legacy Fix) | 2.2.0 | Advanced | View mode is SurfaceView | Off | Corrects scaling on some older devices. Only use it if the image looks distorted or shifted. Needs a reconnect. |

**Resolution:** Auto, 480p (800x480), 720p, 1080p, 1440p (2K), 2160p (4K). The list marks the
resolution recommended for your panel, and flags anything 2560 pixels wide or more as high
bandwidth. 1440p and above are only negotiated when an HEVC decoder is available (hardware, or
software when you have forced software decoding) and the device runs Android 7 or newer. Otherwise
the choice is silently capped to what the panel and decoder can carry.

**Screen mode:** Normal (All bars visible), Immersive (Overlay Notch), Hide status bar only,
Immersive (Avoid Notch).

**View mode:** SurfaceView, TextureView, GLES20. TextureView is the default. GLES20 is required for
the Android Auto monochrome option.

**Screen orientation:** System Default, Auto (Sensor), Landscape (0 degrees), Landscape Reverse
(180 degrees), Portrait (90 degrees), Portrait Reverse (270 degrees).

## Theming

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Loading screen | 3.0.0 | Basic | always | Default | Opens the loading screen editor. See its own section below. |
| Customization | 3.3.0 | Basic | always | — | Opens the home screen appearance editor. See its own section below. |
| Dark Mode Settings | 1.0.0 | Basic | always | — | Opens the dark mode screen. See its own section below. |

## Video

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Force Software Decoding | 1.5.0 | Advanced | always | Off | Decodes video on the CPU. May fix a black screen or a crashing hardware decoder, at a cost in performance. |
| Software Decoder Source | 3.1.1 | Advanced | previous row is on | Bundled FFmpeg | Which software decoder to use: the FFmpeg build shipped with the app, or the device's own MediaCodec software decoder. |
| Video Codec | 1.5.0 | Basic | always | Auto | Auto, H.264 or H.265. The app announces exactly one codec to the phone, so this is a real choice and not a preference order. |
| FPS Limit | 1.5.0 | Basic | always | **60** | 30 or 60. 30 is steadier on a weak link. |
| Lower video on a 2.4 GHz-only radio | 3.3.1 | Advanced | always | **On** | When this unit's WiFi has no 5 GHz band, asks the phone for at most 720p and 30 fps regardless of the settings above, because a 2.4 GHz link cannot carry more without stuttering. Applied immediately. |
| Request decoder low-latency mode | 3.3.0 | Advanced | always | Off | Sets the vendor low-latency key when configuring the video decoder, for more responsive touch on capable hardware. Falls back automatically if the decoder rejects it. Applied immediately. |

## Input Settings

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Keymap | 1.0.0 | Basic | always | — | Opens the key mapping screen. See its own section below. |
| Enable Rotary Controller | 2.1.0 | Advanced | always | Off | Announces support for physical rotary knobs and wheels, iDrive style. Turn it off if your touch screen stops working correctly. |
| Send Media Buttons To Android Auto | 3.2.4 | Advanced | always | Always | Whether steering wheel and hardware media buttons (play, pause, next, previous) reach Android Auto or stay with the head unit's own player. Always, Automatic, or Never. |

Only the media buttons are affected by that last row. Rotary controllers, the D-pad, Back and Enter
always reach Android Auto.

## Audio

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Audio Sink | 1.8.0 | Basic | always | On | Whether this unit plays Android Auto's audio at all. Off leaves the sound on the phone. |
| Static Audio Focus | 2.3.1 | Advanced | Audio Sink on | Off | Makes the phone believe audio focus is always held, so a generic head unit does not lose its audio routing. Also ducks media in software while a navigation or assistant prompt plays, and restores it 1.5 seconds after the prompt ends. |
| Pause Other Audio During Playback | 3.2.4 | Advanced | Audio Sink on | Automatic | Whether Android Auto playback takes system audio focus, which silences other sources such as a built-in FM radio. Automatic, Always, or Never. |
| Audio Streams | 3.3.0 | Basic | always | — | Opens the per-channel routing screen. See its own section below. |
| Use AAC Audio | 1.8.0 | Advanced | always | Off | Requests compressed audio instead of PCM to save wireless bandwidth. Experimental. |
| AAudio output (experimental) | 3.5.0 | Advanced | Android 8.0+ | Off | Low-latency media audio output backend using the Android NDK AAudio API instead of Java AudioTrack. Automatically falls back to AudioTrack if unavailable on the device. |
| Hardware DSP Equalizer Trigger | 3.2.0 | Advanced | always | Off | Attaches a dummy equalizer effect to the audio session to force hardware DSP routing on head units that need it. Leave it off if you use ViPER4Android or similar. Needs a reconnect. |
| AA now playing on media session | 2.2.1 | Advanced | always | Off | Mirrors the phone's track title, artist, duration and album art into this device's system media session and notification, so a dashboard or lock screen can show it. |
| Auto-resume playback on reconnect | 3.3.1 | Advanced | always | Off | If music was playing when a connection dropped, resumes it automatically when the phone comes back within 60 seconds. |
| Microphone Settings | 1.0.0 | Basic | always | — | Opens the microphone screen. See its own section below. |
| Audio Volume Offset | 1.14.0 | Basic | always | 100% each | Independent gain for the three Android Auto audio channels, 0 to 200 percent. |
| Audio Latency Multiplier | 2.2.0 | Advanced | always | **8x** | Size of the internal audio buffer, as one of 1x, 2x, 4x, 8x. Lower means less lag and better voice commands; higher means less stuttering on an unstable link. |
| Audio Queue Capacity (Backpressure) | 2.2.0 | Advanced | always | **50 chunks** | How many audio chunks may wait to be played before the app starts dropping them. Bounding this stops audio drifting further and further behind on a slow link. Choices are 10, 20, 50, or Unbounded. |

**Pause Other Audio During Playback.** *Automatic* takes focus, then gives up permanently for this
device if it notices that taking focus is what silenced the phone in the first place, which is what
happens when the phone is also connected as a Bluetooth audio sink. Re-picking the mode clears that
memory. *Always* and *Never* do exactly what they say.

**The three audio channels** are Media, Guidance/Navigation, and System Sounds/Notification.

## UI

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Hide the Clock | 3.3.0 | Advanced | always | Off | Hides the clock in the projected Android Auto status bar. |
| Hide the Phone's Signal | 3.3.0 | Advanced | always | Off | Hides the signal strength indicator. May not work on newer versions of Android Auto. |
| Hide the Phone's Battery Level | 3.3.0 | Advanced | always | Off | Hides the battery indicator. Same caveat. |

## Backup

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Export settings | 3.0.0 | Advanced | always | — | Saves a JSON backup. Redacts sensitive credentials (Wi-Fi passwords, BSSID overrides). Offers a file picker, Downloads folder, app backup folder, or share sheet. |
| Import settings | 3.0.0 | Advanced | always | — | Restores from a backup, from a picker, Downloads, or the app backup folder. Restoring anything that affects video or audio restarts the session. |

## Reset

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Reset to Defaults | 1.0.0 | Advanced | always | — | Clears all configuration, cached data and auto-connect state, then restarts the app on factory defaults. Asks first. |

## More Features

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Use as Car Launcher | 3.5.0 | Basic | always | Off | Registers Open Headunit as a system Home screen app (CarLauncherAlias), opening when the car or head unit Home button is pressed. |
| Default Home App | 3.5.0 | Basic | Use as Car Launcher is on | Not set | Shows current default launcher status (Active / Not set) and opens the system role chooser to set Open Headunit as default. |
| Show Floating Launcher Button | 3.4.0 | Advanced | always | Off | Displays a persistent floating button overlay over Android Auto projection to jump directly back to the car's OEM or custom home launcher. Requires the "Display over other apps" permission. |
| Connection Status Indicator | 3.5.0 | Advanced | floating button is on | Off | Fades the floating button to Disconnected Opacity when no phone is connected, and returns to normal Opacity while connected. At 0% disconnected opacity, the button is hidden and lets taps through. |
| Button Size | 3.4.0 | Advanced | floating button is on | 50 dp | Adjusts button size (32 dp to 120 dp). |
| Opacity | 3.4.0 | Advanced | floating button is on | 80% | Adjusts transparency while connected (10% to 100%). |
| Disconnected Opacity | 3.5.0 | Advanced | connection status indicator is on | 30% | Transparency of the floating button when no phone is connected (0% to 100%). |
| Position X / Y | 3.4.0 | Advanced | floating button is on | 0 / 100 | Resting coordinates of the floating button on the screen. |
| Android Auto Exit Action | 3.4.0 | Advanced | always | OEM Launcher | What happens when the exit button in Android Auto or the floating button is pressed: **OEM Launcher** (switches to vehicle launcher), **App Home** (returns to Open Headunit home), or **Disconnect** (ends session). |

## Debug

| Setting | Since | Tab | Shown when | Default | What it does |
|---|---|---|---|---|---|
| Performance overlay | 3.5.0 | Advanced | always | — | Opens the performance overlay sub-screen to choose corner position and toggle individual metric lines (FPS, CPU, Temperature, Frame age). Replaces the old inline toggle. |
| Force memory profile | 3.2.6 | Advanced | always | Measure | Overrides the app's own measurement of how much memory this device has, which sets the video buffer budget. Measure, Constrained, Normal, Ample. Applied immediately. |
| Simulate a slow decoder | 3.3.0 | Advanced | always | Off | Holds each frame for a fixed delay before feeding it to the decoder, to reproduce a slow-decoder fault. Off, 10 ms, 25 ms, 40 ms, 100 ms. Applied immediately. |
| Video fault injection | 3.2.6 | Advanced | always | Off | Deliberately damages the video stream to test the decoder's recovery. Off, drop first fragment, drop middle fragment, drop last fragment, hide start code, drop middle fragment in reader. Applied immediately. |
| Fault rate (one in N) | 3.2.6 | Advanced | fault injection is on | 1 in 300 | How often to inject. 1 in 10, 30, 100, 300, 1000, 3000. |
| Fault budget | 3.2.6 | Advanced | fault injection is on | Whole session | Stops injecting after a set number of faults, or keeps going all session. 5, 10, 30, 100 faults. |
| Log Level | 2.0.0 | Advanced | always | Info | Verbose, Debug, Info, Warning, Error, Silent. **Silent also switches background capture off.** Bug reports usually need Verbose: Info omits the connection lines that carry the signal. Applied immediately. |
| Log Source | 3.0.0 | Advanced | always | Logcat | **Logcat:** the Android system buffer, which needs ADB permissions on newer Android versions. **Direct to file:** the app writes its own events straight to a file, which needs no permission. |
| Log Storage Location | 3.2.3 | Advanced | always | Default (App Storage) | Default keeps logs in the app's private folder; Downloads Folder puts them somewhere a file manager on a legacy head unit can actually reach. Asks for storage permission. |
| Start Capturing Logs | 2.2.2 | Advanced | always | Off | Begins recording. The row turns into Stop Capturing Logs while it runs. |
| Copy Logs to Clipboard | 3.4.0 | Advanced | logs captured | — | Copies captured logs to the clipboard with Android 4 Binder size safeguards for quick bug reporting. |
| Export Logs | 2.2.2 | Advanced | always | — | Saves the captured log somewhere you can attach it to a bug report. |
| Allow external configuration | 3.4.0 | Advanced | always | Off | When enabled, allows external automation applications (Tasker, MacroDroid, ADB) to change settings remotely via broadcast intents (`AutomationReceiver`). |

## Info

| Setting | Since | Tab | Shown when | What it does |
|---|---|---|---|---|
| Version | 1.0.0 | Basic | always | The installed version. |
| Report a problem | 3.2.0 | Basic | always | Help text, the reporting rules, and a QR code that opens the issue list on another device. A free GitHub account is needed to file one. |
| About &amp; Support | 1.0.0 | Basic | always | Project information. |

---

# Vehicle information

Reached from *Settings, General*. Everything here is sent to Android Auto every time you connect.
Has a Save button.

| Setting | Since | Default | What it does |
|---|---|---|---|
| Display name | 2.1.1 | Open Headunit | The name your phone shows for this vehicle. |
| Make (vehicle) | 2.1.1 | Google | Vehicle manufacturer, for example Honda or Toyota. |
| Model (vehicle) | 2.1.1 | Desktop Head Unit | Vehicle model, for example Civic or Corolla. |
| Year | 2.1.1 | 2025 | Vehicle year. Rejected if it is not a valid year, or later than this one. |
| Vehicle ID | 2.1.1 | headlessunit-001 | Internal identifier only. **Changing it makes your phone treat this as a different car and reset your Android Auto preferences for it.** |
| Vehicle Type | 3.3.0 | Car | Car, Truck, or Motorcycle. Forced to Motorcycle whenever the head unit microphone is switched off, because that is what makes the phone record for itself; the screen says so when it happens. |
| Right-hand drive | 1.10.0 | Off | Positions the projected UI for right-side driving. |
| Make (head unit) | 2.1.1 | Google | Head unit manufacturer. |
| Model (head unit) | 2.1.1 | Desktop Head Unit | Head unit model. |

**A warning the app gives you in place, worth repeating here:** setting a real car brand as the
make shows that brand's logo on the Android Auto exit button, but Android Auto then stops listing
apps you installed from outside the Play Store. Set it back to `Google` to get those apps listed
again.

---

# Dark Mode Settings

Reached from *Settings, Theming*. Has a Save button. Two independent selectors: one for the app's
own interface, one for the projected Android Auto interface.

## Dark Mode (Application)

| Setting | Since | Shown when | Default | What it does |
|---|---|---|---|---|
| Dark Mode (Application) | 2.0.2 | always | Automatic (System) | How the app's own interface picks light or dark. |
| Use Extreme Dark | 2.0.2 | theme is not a fixed one | Off | Pure black background when dark is active, for OLED panels. |
| Light Sensitivity / Brightness Level | 2.0.2 | theme is Light Sensor or Screen Brightness | 100 | The threshold to switch at. The row shows the current live reading beside it, so you can pick a number that means something. |
| Night Mode Start Time / End Time | 2.0.2 | theme is Manual Time | 19:00 / 07:00 | When to switch. |
| Sunrise/sunset location | 3.2.0 | theme is Auto (Sunrise/Sunset) | GPS (automatic) | GPS, or a fixed point you pick once. A fixed point works with no GPS at all. |
| Enter coordinates | 3.2.0 | previous row is Fixed point | 32.0864, 34.7558 | Latitude and longitude, typed or picked on a map. |

**App theme options:** Automatic (System), Clear, Dark, Extreme Dark, Auto (Sunrise/Sunset), Manual
Time, Light Sensor, Screen Brightness, Car Headlight Signal (ILL+), Location (by area).

*Car Headlight Signal (ILL+)* follows the illumination line the car's own wiring provides, so the
app goes dark exactly when the headlights come on.

## Dark Mode (Android Auto)

| Setting | Since | Shown when | Default | What it does |
|---|---|---|---|---|
| Dark Mode (Android Auto) | 1.0.0 | always | Auto (Sunrise/Sunset) | The same idea, applied to the projected Android Auto interface. For Auto, the row shows the computed sunrise and sunset. |
| Light Sensitivity / Brightness Level | 1.11.0 | Light Sensor or Screen Brightness | 100 | As above. |
| Night Mode Start Time / End Time | 1.11.0 | Manual Time | 19:00 / 07:00 | As above. |
| Sunrise/sunset location and coordinates | 3.2.0 | Auto, and the app theme is not also Auto | GPS | Shared with the pair above; shown once. |
| Make Android Auto Monochrome | 2.0.2 | night mode is not Clear | Off | Desaturates the projected picture at night to cut glare. **Requires the GLES20 view mode**, and offers to switch you to it. |
| Desaturation | 2.0.2 | previous row is on | 100% | How far to desaturate, 0 to 100 percent. |

**Android Auto night mode options:** Auto (Sunrise/Sunset), Clear, Dark, Manual Time, Light Sensor,
Screen Brightness, Car Headlight Signal (ILL+), Location (by area).

## Location

Only shown when either selector above is set to *Location (by area)*.

| Setting | Since | Default | What it does |
|---|---|---|---|
| Applies to | 3.2.0 | — | Whether the location rule drives the App theme, Android Auto, or Both. |
| Outside saved places | 3.2.0 | Light | Which appearance to use when you are not inside any saved place. |
| Saved places | 3.2.0 | None | Opens the Locations screen below. |

---

# Locations (saved places)

Reached from *Dark Mode Settings, Location*. Applied immediately, no Save button. Uses GPS.

Set a light or dark look for an area, active while you are inside it. Each saved place has a name,
a radius in metres and a light or dark choice, edited on a map picker. The screen adds a live
status line showing which place you are currently inside, if any.

---

# Auto-start settings

Reached from *Settings, Automation*. Has a Save button. Rows are hidden according to your connection
mode: USB rows need USB, WiFi rows need WiFi, Bluetooth rows need WiFi or Self Mode.

The screen opens with a warning that some devices need auto-start enabled and battery optimization
removed in their own system settings (DuraSpeed, Quick Boot and similar) before any of this works.

| Setting | Since | Shown when | Default | What it does |
|---|---|---|---|---|
| Start on boot | 2.1.0 | always | Off | Opens the app when the device starts. Needs the "display over other apps" permission on Android 10 and newer. |
| Start on screen on | 2.1.1 | always | Off | Opens the app every time the screen turns on. |
| Listen for USB Devices | 2.2.2 | USB mode | On | Whether the Android system permission prompt appears when a USB device is plugged in. Separate from auto-start, so a non-phone peripheral does not raise a prompt. |
| Auto-start on USB | 1.15.0 | USB mode | Off | Opens the app and tries to connect when a USB device is plugged in. |
| Reopen on reconnection | 2.1.0 | Auto-start on USB is on | On | After you press Exit, the app keeps watching USB in the background and reopens when a device comes back. |
| Auto-start on Bluetooth | 1.14.0 | WiFi or Self Mode | Not set | Opens the app when one of the chosen paired devices connects over Bluetooth. |
| Device to wake for wireless Android Auto | 3.3.1 | Native wireless mode | Not set | Which phone this unit briefly connects to over Bluetooth to wake Android Auto up. **Separate from the row above since 3.3.1**: before that, a completed handshake added the phone to the auto-start list whether or not you wanted it there. |
| Wake every paired device | 3.3.1 | Native mode, and no device chosen above | On | With nothing chosen, connect briefly to every paired device in turn instead. |
| Auto-disconnect on Bluetooth | 3.3.1 | WiFi or Self Mode | Not set | Ends the session, the way the Exit button does, when a chosen device's Bluetooth goes away. |
| Wait before disconnecting | 3.3.1 | a disconnect device is chosen | 5 s | Grace period before an absence counts, so walking briefly out of range does not end the session. Can be set to Immediately. |
| Auto-start on WiFi | 2.3.0 | Android 12L or older, WiFi mode | Off | Opens the app when a named WiFi network is joined. Legacy: Android's background restrictions from version 8 onward make this unreliable, and the app says so. |
| WiFi SSID | 2.3.0 | previous row is on | Not set | Which network triggers it. |

If you revoke the "display over other apps" permission, the app switches the affected rows off by
itself the next time you open this screen, and tells you.

---

# Auto-Connect Settings

Reached from *Settings, Automation*. Has a Save button.

These methods run when the app opens. Enable the ones you want, then drag to set the order. The
first enabled method that succeeds is used.

| Setting | Since | Shown when | Default | What it does |
|---|---|---|---|---|
| Auto-Connect Delay | 3.3.0 | always | None (Instant) | Waits before the first attempt, which helps when WiFi needs a moment to wake up. Presets are 0, 2, 5, 10, 15, 20 and 30 seconds, plus a custom value up to 60. |
| Auto-Connect Last Session | 1.10.0 | always | Off | Reconnects to the last device used, USB or WiFi. |
| Auto start Self-Mode | 1.10.0 | always | Off | Starts the local Android Auto session. |
| Auto-connect USB device | 1.15.0 | USB mode | Off | Connects when exactly one compatible USB device is present. |

---

# Audio Streams

Reached from *Settings, Audio*. Has a Save (Reconnect needed) button.

Android Auto sends audio on three channels. This screen decides which Android system stream each
one plays on, which is how you get navigation out of one output and music out of another. Each row
has a speaker button that plays a test tone through the stream you picked, before you commit.

| Setting | Since | Shown when | Default | What it does |
|---|---|---|---|---|
| Separate Audio Streams | 2.2.2 | always | Off | Give the three channels their own output streams instead of one shared multimedia stream. May not work correctly on some devices. |
| Media | 3.3.0 | always | Music | App playback: music, podcasts, radio, audiobooks. The only channel sent in stereo, at 48 kHz. With Separate Audio Streams off, this one row carries every channel. |
| Guidance / Navigation | 3.3.0 | Separate Audio Streams on | Voice Call | Spoken turn-by-turn directions and the voice assistant's replies, 16 kHz mono. |
| System Sounds / Notification | 3.3.0 | Separate Audio Streams on | Notification | Android Auto's own alerts, chimes and notification sounds, 16 kHz mono. |

The stream list is read from the device, so head units with vendor-specific outputs show those too,
and the screen says when it has found some.

---

# Microphone Settings

Reached from *Settings, Audio*. Has a Save (Reconnect needed) button: every change here restarts
the session.

| Setting | Since | Shown when | Default | What it does |
|---|---|---|---|---|
| Head unit microphone | 3.3.0 | always | On | Off means this device never records and the phone uses its own microphone instead. That needs Android 11 or newer on the phone. Switching it off also makes the app report this vehicle as a motorcycle, which is what makes the phone record for itself. |
| Mic capture rate | 1.0.0 | microphone on | 16000 Hz | Tap to switch between 16000 and 48000 Hz. This is a compatibility fallback only: the app always tries 16 kHz first and only uses this if the hardware refuses. Android Auto always receives 16 kHz, 16-bit mono whatever you pick. |
| Microphone Input Source | 1.13.3 | microphone on | Default (System decides) | Which Android audio source to record from. |
| Echo cancellation (AEC) | 2.3.0 | microphone on | Off | Removes echo from the microphone. Disable if you get silence or distortion. Greyed out with an explanation when the device has no such effect. |
| Noise suppression (NS) | 2.3.0 | microphone on | Off | Reduces background noise. Android Auto expects this off on a single microphone. Same availability check. |
| Automatic gain control (AGC) | 2.3.0 | microphone on | Off | Adjusts microphone volume automatically. Android Auto expects this off. Same availability check. |

**Input sources:** Default (System decides), Built-in Microphone (Raw input), Voice Recognition
(Noise reduced), Voice Communication (Echo and noise cancelled), Bluetooth Headset (SCO).

---

# Pixel density (DPI)

Reached from *Settings, Graphic*. Has a Save (Reconnect needed) button.

A higher DPI makes Android Auto's icons and text larger, so less fits on screen. Set it to
Automatic to use the device's own density.

| Setting | Since | Default | What it does |
|---|---|---|---|
| Automatic | 1.3.0 | On | Uses the device density, which the row shows. |
| DPI | 1.3.0 | device density | A typed value, with S, M, L and XL presets and an animated preview of the result. |
| Override minimum density floor | 3.5.0 | Off | Allows picking a high DPI that results in a canvas smaller than Android Auto's standard 748x450 dp minimum floor (or below 730 dp in portrait orientation where Google Maps might ignore touches). |

The screen warns in red when the resolution you chose is higher than your panel, naming the
resolution it is actually limited to and confirming that the DPI is calculated for that.

---

# Loading screen

Reached from *Settings, Theming*. Applied immediately, no Save button.

Replaces what you see while Android Auto is starting. The screen shows a live preview, the
recommended resolution and aspect ratio for your panel, and the supported formats: images (PNG,
JPG, BMP, WEBP, GIF) and videos (MP4, MKV, WEBM, 3GP), up to 10 MB.

| Setting | Since | Shown when | Default | What it does |
|---|---|---|---|---|
| Select file / Remove | 3.0.0 | always | none | Picks the image or video, or clears it. |
| Show "Android Auto is starting" text | 3.0.0 | media is set | Off | Whether the status text is drawn over your media. |
| Keep aspect ratio | 3.0.0 | media is set | On | Letterbox rather than stretch. |
| Scale | 3.1.0 | media is set | 100% | Resizes the media to fit your panel. |
| Loop short animations | 3.0.0 | media is a video | On | Repeats the video while loading. |

---

# Customization

Reached from *Settings, Theming*. Applied immediately, no Save button.

## Background Image

| Setting | Since | Shown when | Default | What it does |
|---|---|---|---|---|
| Background type | 3.3.0 | always | Default (Classic Blue) | Default, Gradient, or Custom Image. |
| Choose Image / Reset to Default | 3.3.0 | type is Custom Image | none | Picks a JPG, PNG or WebP from storage, or reverts to the built-in background. |
| Background at Night | 3.3.0 | always | Dim (50%) | How the home background behaves in dark mode: Dim, Pure Black (OLED), or Unchanged. |

## Button Colors and Gradients

| Setting | Since | Default | What it does |
|---|---|---|---|
| Self Mode / USB / WiFi / Settings Button | 3.3.0 | built-in gradients | A custom colour for each of the four home screen buttons. |
| Switch to monochrome at night | 3.3.0 | Off | Turns the coloured buttons subtle grey in dark mode, to cut glare while driving. |
| Set all buttons to monochrome | 3.3.0 | — | Sets all four to grey at once. |
| Reset All Button Colors | 3.3.0 | — | Back to the built-in gradients. |

## Button Size

| Setting | Since | Default | What it does |
|---|---|---|---|
| Button Size | 3.3.0 | 100% | Scales the four home buttons, 60 to 120 percent, with a full-screen live preview while you drag. |
| Reset Button Size | 3.3.0 | — | Back to 100 percent. |

## UI Scale

| Setting | Since | Default | What it does |
|---|---|---|---|
| UI Scale | 3.4.0 | 100% | Fine-tunes the overall interface and typography scale (100% to 150%) across menus, dialogs, and settings. Moved from General in 3.4.0. |
| Reset UI Scale | 3.4.0 | — | Reverts UI Scale to 100 percent. |

---

# Keymap

Reached from *Settings, Input Settings*. Tap an action, then press the physical key you want to
assign to it. The toolbar has a Reset.

24 actions can be mapped: Soft Left, Soft Right, Back, D-pad Up, D-pad Down, D-pad Left, D-pad
Right, D-pad Center, Media Play, Media Pause, Media Play/Pause, Media Next, Media Previous, Search,
Call, End Call, Music, Nav, Night, Enter, Home, App Switch, Button A, Button B.

Beyond this remapping, the app also listens for the proprietary broadcasts head unit vendors send
for their own steering wheel and panel keys: 23 broadcast actions across about 13 vendor families
(generic Android media button, Huayu/Hyundai, Geely/Flyme, ECARX, NWD, Microntek, Winca,
FlyAudio/C3, IKeyClick, Eryanet/Eonon, BZ/Joying, Tencent QQMusicCar, Kuwo), plus a separate
root-based channel for FYT UIS787x and UIS786x units. Those need no configuration; they are matched
automatically.

---

# Permissions

Reached from *Settings, General*. Not app settings, but Android permissions, with an **Enable all**
button so you can grant them in one pass rather than meeting each prompt mid-connection.

Microphone, Location, Nearby devices, Notifications, Display over other apps, Modify system
settings, Storage. Each is shown only on the Android versions that have it.

Location deserves a note: with location services off, Android masks the WiFi Direct MAC address,
and a masked address makes the phone reject this unit's credentials. That is the usual cause of a
wireless handshake that gets as far as sending credentials and no further.

---

# Quick Settings

Not reachable from the Settings screen. This is the sheet you pull up during an active projection
session, for the things worth changing without disconnecting. Every change here applies
immediately.

**Audio:** Audio Volume Offset, Audio Latency Multiplier, Audio Queue Capacity.

**Graphic:** Dark Mode (Android Auto), Screen orientation, Screen mode, Stretch to fill screen,
HUD Mode, View mode, Show FPS Counter.

**Automation:** Disable Video-Lock (Fake Speed), Close app on disconnect, Export Logs.

Each is the same setting described in its own section above, and changing it here changes it
everywhere.

---

# Performance overlay

Reached from *Settings, Debug*. Has a Save button.

Configures the real-time telemetry overlay displayed during projection.

| Setting | Since | Default | What it does |
|---|---|---|---|
| Show Performance Overlay | 3.4.0 | Off | Master switch to show or hide the overlay. |
| Overlay Position | 3.4.0 | Left | Sits in the top-left or top-right corner. |
| FPS | 3.5.0 | On | Displays real-time decoding and rendering frame rate. |
| CPU | 3.5.0 | On | Displays application and system processor utilization. |
| Temperature | 3.5.0 | On | Displays device temperature telemetry (TEMP). |
| Frame age | 3.5.0 | On | Displays render latency / age delta of frames from decoder to screen (FRAME). |

---

# Exiting and Picture-in-Picture

Not settings, but the two things people look for on this page.

Picture-in-Picture works on Android 8.0 and newer, and keeps Android Auto in a small window while
you use something else, such as the car's own radio app.

The exit dialog is raised by the Back button or a two-finger swipe in from the left edge, and
offers:
* **Stop Connection** (ends session cleanly)
* **End Session, Stay Ready** (ends projection session but keeps WiFi Direct group alive so the phone can reconnect automatically)
* **Enter PiP** (switches to Picture-in-Picture window)
* **Move to Background** (minimizes app to background)
