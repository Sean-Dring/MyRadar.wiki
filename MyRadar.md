# Welcome to the MyRadar wiki!

An experimental Android app for spoken X-, K-, and Ka-band alerts from paired
detectors (iRadar 100, 200, 230, 900, 950, other "iRAD" models, and S-Series). It uses Bluetooth Classic SPP and Android's installed
offline English text-to-speech voice. The app has no Internet permission and
does not use accounts, maps, community alerts, subscriptions, or web APIs.

##Supported detector models

The app detects the model automatically on connect (from the detector's reply, or
failing that its Bluetooth name). There is no manual model setting.

| Model | Family | In the TEST sequence | Notes |
|-------|--------|----------------------|-------|
| i100, i200 | iRadar legacy | X, K, Ka, laser, POP | The 100 is documented only by a quick start guide |
| i230 | iRadar (generic "iRAD") | X, K, Ka, laser, POP, VG-2 | The only model whose spec sheet lists VG-2 |
| i900, i950 | iRadar Atom | X, K, Ka, laser, POP | |
| iRAD | Any other "iRAD…" name | X, K, Ka, laser, POP | Fallback for unrecognised iRAD detectors |
| S-Series | S120R, S120EU, S125, S155 | X, K, Ka, laser, POP | Detected by Bluetooth name |

Real alerts of any type are always shown, whatever the model. All families
share the same alert packet format as far as the original app shows, but none has
been verified on real hardware yet; the i200, i950, generic iRAD and
S-Series support is based on the original app's code and is untested. The original
app's 7800, 9200, dash-cam and CB-radio models are not supported.

_Requires Android 8.0 (API 26) or newer._

Audio: alerts are spoken as navigation-style prompts with transient "may duck"
audio focus, so music lowers while the band is announced and then restores.
If an intercom, phone call or other priority audio takes focus, the app stops
speaking rather than talking over it (the screen cue still shows). Speech is
played at 35% player volume to avoid clipping (each phrase is rendered to a file and
played with a fixed player gain, because speech engines often ignore their own volume
setting; change `SPEECH_VOLUME` in `RadarConnectionService` to tune it). The app never changes system volume or
Bluetooth routing, so Sena, Interfone and Cardo intercoms keep working as normal.

## Use

1. On first launch, read and accept the **Safety notice** (Decline closes the app). It is shown once.
2. Pair your detector (iRadar 100/200/230/900/950, other iRAD, or S-Series) in Android Bluetooth settings.
3. Install an offline English speech voice in Android's text-to-speech settings.
4. Open MyRadar. The top row has two buttons: **Connect/Disconnect** and
   **MENU**. Grant Bluetooth permission (and notification
   permission on Android 13 or newer), select the paired detector from the list, and tap
   the left button (**Disconnected**). It shows **Connecting…** and then **Connected**;
   tap it again at any time to disconnect.
   On connect the app asks the detector for its model (the Bluetooth name is used as
   a fallback), speaks it (e.g. "Detected I 230"), shows it on the button (**Connected · i230**) and in **Troubleshoot**;
   it is cleared again on disconnect. The alert test includes the VG-2 step unless
   the detected model doesn't list VG-2 (only the 230 does). Real alerts of any type are always shown.
5. Keep the foreground connection active; the notification shows connection
   status, and problems are shown as a short message. The phone's audio routing determines whether speech is heard through
   a connected motorcycle intercom.

## Build

Build a debug APK with Android SDK 35 using the included Gradle wrapper:

```text
gradlew.bat :app:assembleDebug
gradlew.bat :app:testDebugUnitTest
```

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

## Sideloading on a phone

Copy `release\MyRadar-0.10.9.apk` to the phone (USB, cloud drive or email)
and open it from the Files app. Allow "Install unknown apps" for that app when
prompted. The release build is signed with `myradar-release.keystore`; keep that file
and its password file safe, as updates must be signed with the same key. The demo
detector is not included in the release build.

## Screen

The screen is a single large box for glancing: grey = not connected, green =
connected and clear, yellow = X band, amber = K band, red = Ka band, with a
5-segment signal-strength bar (more segments = stronger signal, i.e. closer).
The cue stays up while alert packets keep arriving (2 s after the last one) and
at least until the spoken band announcement finishes, then returns to green.
Ka is spoken as "K A band". The screen stays on while the app is open.
Button presses and detection are also announced by voice: "Connected" and
"Disconnected" (connect button), "Detected I 230" (once per connection, when the model
is identified), "Muted" / "Unmuted", and "City mode" / "Rural mode". These prompts
wait for any speech in progress, are skipped while an alert is showing, and respect MUTE
(only "Muted" / "Unmuted" are spoken while muted, to confirm the change).
The app follows the phone's rotation in all four orientations (portrait, upside-down
portrait and both landscapes): in landscape the alert box fills the left
half and the signal bar, buttons and status stack on the right.

### Using a separate mapping app

If your Android device and both apps support split screen, you can show MyRadar
alongside a separate mapping app such as Google Maps, Waze or Sygic. While safely
stopped, connect MyRadar and open the mapping app. Open Android's Recent apps,
tap an app's icon, choose **Split screen**, and select the other app. Adjust the
divider as needed; exit using the divider or the device's split-screen controls.
The steps and availability vary by Android device and app.
The Mute and City/Rural button labels automatically shrink to fit a single line
in narrow windows, including split screen, while retaining their normal button sizes.

#### Split-screen examples

Portrait: MyRadar above Google Maps.

![MyRadar and Google Maps in portrait split screen](<Documents/Split Screen (Portrait).png>)

Landscape: MyRadar beside Google Maps.

![MyRadar and Google Maps in landscape split screen](<Documents/Split Screen (landscape).png>)

The mapping app supplies its own maps and guidance; MyRadar does not change
its map colours. Test split-screen visibility and both apps' audio through your
intercom before riding. Set up and operate the phone only while safely stopped.

**Status** on the Home Screen shows a short snapshot and reads it aloud, even
when MUTE is on. When connected, it includes the detected model, connection
duration, age of the last valid detector frame, detector-reported voltage and
SmartPower state with reading ages. Unsupported or missing data is unknown;
the simulated detector is identified as simulated. Disconnected/reconnecting
states are shown without stale detector readings. Recent traffic confirms
communication, not that radar detection or audio can never fail.

The window closes when the spoken audio finishes, not when speech synthesis
finishes. A radar alert or connection change dismisses it; alerts always take
priority. During an existing alert the button reports that status is unavailable.
If speech cannot start, is interrupted by another audio source, or does not
complete, the window says so and stays open until **Close**. You can also close
it early, which stops the status speech. No detector command is sent by Status.

Two large buttons sit under the signal bar while connected. MUTE silences the
spoken alerts on the phone (the screen cues always continue), and tapping it
again unmutes. The mode button is a single toggle between CITY MODE and RURAL
MODE (the detector's city/highway sensitivity, using the same command as the
original app). The app reads the detector's current mode on connect and shows it.

The MENU button, to the right of the Connect/Disconnect button, opens a dark,
scrollable panel of Home Screen-style buttons: **Refresh paired devices**,
**Open Bluetooth settings**, **Troubleshoot**, **Event log**, and
**Export troubleshooting**. Debug builds
also include the simulated detector. Troubleshoot works with or without a detector
connected. It first opens a live **connection report** (app version and build, selected detector and
address, detected model and where it came from, the detector's ID and firmware
reply, connection state/channel/attempts/last error, bytes and frames received,
the last raw frame, speech-voice status, phone and Bluetooth/paired-device info).
Nothing is cached between connections: the report is cleared on every disconnect
and shows "not detected" until the current link identifies the detector.
It re-asks the detector for its ID each time it opens. **Copy** puts the report on
the clipboard to paste into a message. **Run alert test** then steps through X, K,
Ka, laser, POP and VG-2 (4 s each) with the matching screen cue and spoken alert,
so you can check your intercom. While the alert test runs the dialog button reads STOP;
tap it to cancel; a real detection also cancels it. The test follows the
MUTE setting, so unmute first to hear it.

Laser (purple), POP (cyan) and VG-2 (brown) alerts are also shown and spoken
("Laser", "Pop", "V G 2"). Laser, POP and VG-2 are presence-only alerts, so the signal bar
is always full for them. For X, K and Ka the radar frequency in GHz is shown
beside the signal strength. The cue clears about half a second after the detector
sends its "no alert" packet, with the 2 s timeout as a fallback.

If the Bluetooth link drops (for example the detector loses power when the
ignition goes off) the screen shows RECONNECTING and retries every 5 s until you
tap the Connected/Connecting button to disconnect.

There is no connected-session or no-alert timeout. While connected to a real
detector, the app sends a read-only settings request every 30 s to maintain
outbound traffic during quiet periods; it does not re-identify the model or
disconnect when a reply is absent. This is a mitigation for possible
detector-side idle closure, not proof of the cause of the reported five-minute
i900 disconnect. Only a closed/failed Bluetooth stream or a failed command write
triggers reconnect. MENU > Troubleshoot shows the successful keep-alive write
count (not a detector acknowledgement) and the last error; unexpected EOF is
also recorded. Command frames share one writer so tests, controls and keep-alives
cannot interleave. Manual disconnect cancels maintenance and queued commands.
An i900 hardware test beyond five minutes is still required; an emulator cannot
verify detector firmware or the phone's Bluetooth/power-management behaviour.

The i900 still disconnected at approximately 300 s with 0.10.2; the settings
traffic did not resolve that fault. Version 0.10.3 is a diagnostic update, not a
confirmed connection fix. Troubleshoot now separates live connection data from
**LAST FAILED ATTEMPT (HISTORICAL)**: a failure-time snapshot records whether the
error happened while connecting, opening streams, reading or writing, with the
connection duration, received traffic, last frame and keep-alive write count.
The first failure in an attempt is kept so a subsequent socket-close read error
does not hide an earlier write failure. This historical snapshot survives
reconnection only in memory and is explicitly not current detector data.

## Troubleshooting

### Rolling event log

**MENU > Event log (4 KB rolling)** opens a timestamped history with **Refresh**
and **Copy** buttons. Copy this log soon after a socket fault for troubleshooting.
It persists through reconnects, app restarts and updates, but clearing app data
or uninstalling removes it. Each installed variant keeps its own log.

The app-private, backup-excluded `myradar-events.log` is UTF-8 and capped at
**4096 bytes**, not 4096 characters. It grows from empty, then discards complete
oldest entries to make room for new ones. Entries are limited to 1024 bytes;
long messages end in `...`. Atomic file replacement uses one temporary file
(also at most 4096 bytes), not a growing archive. Disk I/O runs off the UI and
Bluetooth reader threads.

Events include app/service startup, connection attempts and transport fallback,
identification, mode/mute changes, first/invalid-frame samples, 30 s keep-alive
traffic summaries, failures and disconnect/reconnect activity. It deliberately
does not record every packet or speech repeat. Timestamps are UTC. Bluetooth
addresses are redacted; no paired-device inventory, map coordinates or API keys
are recorded. The log may contain the selected detector name in a fault summary;
review it before sharing. Read/write failures go to Android logcat and are shown
when opening the log. This logging does not itself fix the i900 socket fault.

### Export troubleshooting

Select **MENU > Export troubleshooting**, read the privacy notice and choose a
location in Android's file picker. MyRadar saves one UTF-8 text file,
`MyRadar-Troubleshooting.txt`, with the complete current Troubleshoot report
and a separate event-log section. Open your email app and attach that saved
file; the app does not send an email. The report is captured when the file
picker returns, then the current event log is read on the log's I/O queue, so
the snapshots may differ slightly in time. Export does not send a detector
probe or change the 4 KB rolling log.

The report includes the selected detector and the phone's paired Bluetooth
device names and addresses, plus phone and connection information. The event
log retains its existing address redaction. Review the file before sharing it
and choose a storage location you trust. If saving fails, MyRadar shows an
error; the selected file may be empty or incomplete. Cancelling the picker
does not export. The event log is rolling, so export promptly after a fault.

### Read-only SmartPower investigation (0.10.5)

Troubleshoot now shows **SmartPower**, **Supply**, **Replies** (validated settings
reply count and age), and the latest raw **N1 status**. SmartPower is decoded from
byte 14 of a validated detector `R,S` reply (`o` = on, `f` = off); other values
remain explicitly unknown. Voltage is decoded only from three ASCII digits in
bytes 11-13 of a validated detector `N,1` packet, in tenths of a volt. It is the
detector's reported voltage, not an independent measurement of the supply.
Absent/invalid readings are labelled unknown, and ages expose stale readings.

The existing 30 s traffic summary includes this power evidence. SmartPower
changes are logged when settings arrive. First N1 status, significant voltage
changes (at least 0.5 V from the last logged sample), and other N1 payload
changes are sampled at most once per 30 s. The payload-change count excludes
voltage digits and framing/checksum fields; unknown payload bytes are retained
in the raw sample, not interpreted as power flags. Intermediate transitions can
be coalesced; the newest N1 raw frame and power evidence are also preserved in
the failure snapshot. Reconnect clears live power readings.

This update sends no new commands, changes no SmartPower or other detector
settings, and leaves startup probes and 30 s command timing unchanged. It is a
diagnostic release, not a confirmed fix. Cobra's app is currently unavailable
for a working baseline; its static description of SmartPower says 15 minutes,
which does not establish the cause of the observed approximately 307 s failure.
An LED going out and recovery after power-cycling do not distinguish sleep from
a firmware hang or loss of power.

Run these stationary bench tests with the same supply and settings, closing
other detector apps and power-cycling the detector between tests:

1. **A:** note the detector power-on time and connect MyRadar immediately.
2. **B:** note power-on, wait two minutes, then connect MyRadar.
3. For each run, note connection time, LED-out time/behaviour, and any supply
   voltage/current change visible on the bench supply. Continue for ten minutes
   after connection unless it fails first. Repeat A to check consistency.
4. Do not open Troubleshoot or change mode during a timed run: opening
   Troubleshoot sends extra settings/identification probes. Event log viewing
   does not send detector commands.
5. On failure, promptly stop automatic retries with Disconnect and use
   **MENU > Event log > Copy**, then copy the historical Troubleshoot report.
   The bounded log will eventually overwrite old entries. Save each run
   separately, labelled A/B, with your observed times. Log timestamps are UTC;
   use a consistent timezone for your notes.

If B fails at the same time since power-on as A, a power-on-based timer is a
lead. If both fail at the same elapsed connection time, a connection-based
timer/watchdog is a lead. Neither result alone proves SmartPower caused it.
Android Bluetooth HCI snoop capture is a later option to inspect disconnect
ordering without Cobra's app; captures can contain private Bluetooth traffic
and should be filtered before sharing. Disabling SmartPower is a separate
controlled experiment requiring explicit approval.

- Detector LED: red = powered, blue = connected to the phone.
- Android shows "Paired but not connected" until an app connects; that is normal.
  First pairing can take up to 30 s.
- If the connection will not hold, power off the phone's Bluetooth and the
  detector, wait 30 s, then power both back on.
- The app is the only source of alert sound: the detectors are treated as having no
  speaker of their own, so MUTE silences all audio (the screen cues continue).
