# Battery Tray for Windows 11

Check your wireless headset and mouse batteries beside the Windows clock. Click either icon to see both levels, charging status and time remaining when available. Battery Tray keeps checking when you close the dashboard.

**[Download Battery Tray for Windows 11 x64 (.zip)](https://github.com/iulianMP/BatteryTray-Releases/releases/latest/download/Battery-Tray-Windows.zip)** · [Release notes](https://github.com/iulianMP/BatteryTray-Releases/releases/latest) · [Mouse DPI](#mouse-dpi) · [Device compatibility](#device-compatibility)

![Battery Tray dashboard with sample readings. The headset is charging at 57% and the mouse has 75% left.](docs/dashboard.png)

## Get started

1. Download `Battery-Tray-Windows.zip` above. The other release files are for the updater or contain documentation only.
2. Choose **Extract All** and save the folder somewhere you can write to, such as Documents.
3. Double-click `BatteryTray.exe`. Right-click either tray icon to turn **Start with Windows** on or off.

**Keep icons beside the clock** is on by default. If Windows hides them, open the tray arrow and drag both icons beside the clock.

### Why does Windows show a warning?

The `BatteryTray.exe` file in v1.1 has no Windows publisher signature. [Microsoft Defender SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation) may show **Windows protected your PC** when a download has little reputation. **More info** shows the file and publisher details.

Use the ZIP from [this repository’s releases](https://github.com/iulianMP/BatteryTray-Releases/releases) and only proceed if you trust the source. Keep Windows protections enabled. If antivirus software names a threat, stop and investigate.

## Using Battery Tray

| What you want to do | How it works |
| --- | --- |
| Check a level at a glance | Hover over an icon or enable **Show percentages** in **Settings**. A dim icon means there’s no current reading. |
| See both devices | Left-click either icon for **Dashboard**. For a smaller view, right-click and choose **Battery details**. |
| Use a second monitor | Enable **Show on other monitors** for clickable icons on other taskbars. They can hide during full-screen games. |
| Get a reminder | In **Notifications**, choose alerts at **20%, 10%, 5%** or full charge. Full-charge alerts need a reliable reading. |
| Follow charging progress | A highlight moves across the tray bar and a lightning bolt travels along the empty part of the dashboard ring. Toggle both under **Settings → Charging animations**. |
| Track battery drain | **Recent levels** shows six completed half-hours. Live levels and alerts update independently. Open **Battery history** for a 24-hour or seven-day graph. |

**Time remaining** comes from Logitech G HUB when available. Otherwise, Battery Tray can learn an estimate, marked with `~`, after at least 30 minutes on battery and two or more drops totaling at least three percentage points.

## Mouse DPI

Click **Mouse DPI** in the sidebar or the status on the dashboard’s mouse card. Opening this page leaves your sensitivity unchanged.

| Dashboard status | What it means |
| --- | --- |
| **DPI supported** | Battery Tray can read the sensor on this connection. Use **Sensor DPI** to adjust it. |
| **DPI unsupported** | Battery Tray has no sensor controls for this connection. You can still use **Windows speed**. |
| **Asleep**, **Offline** or **DPI unavailable** | Wake or reconnect the mouse and choose **Refresh** to check again. |

**Sensor DPI** changes the selected mouse’s sensitivity and checks the value reported by the mouse. If several mice are available, use the numbered arrow to switch and check the name first. Some mice remember the setting. Vendor software or a profile switch can override it.

- Tested on a **Logitech G502 LIGHTSPEED** with its USB receiver. Other compatible Logitech USB devices and selected ASUS and Razer USB models are experimental.
- A mouse can report a battery level even when Battery Tray cannot change its DPI. Check **Supported models.txt** in the ZIP for details.

**Windows speed** works with any mouse, including Bluetooth. It changes desktop pointer speed for all mice on your Windows account. Sensor DPI stays the same. [Games that use raw input](https://learn.microsoft.com/en-us/windows/win32/api/winuser/ns-winuser-rawmouse) ignore this setting.

**Drag the slider and release to apply.** Press **Esc** while dragging to cancel. Choose **Apply** for presets, typed values or the plus and minus buttons. Each mode has its own **Undo**.

<details>
<summary>Preview the Mouse DPI controls</summary>

![Mouse DPI with a sample G502 LIGHTSPEED set to 800 DPI, a slider and six presets.](docs/mouse-dpi.png)

</details>

## Device compatibility

Battery Tray shows **one headset or pair of earbuds and one mouse** at a time. **Logitech G HUB is optional.** Supported USB receivers and Bluetooth devices can work without manufacturer software.

- **Tested on hardware** — Logitech G502 LIGHTSPEED and PRO X Wireless, with and without G HUB.
- **Other USB receivers** — Selected ASUS ROG, Razer, SteelSeries, HyperX, Corsair, Sony, JBL and other models are included in the receiver list and still need hardware testing. Readings depend on the receiver and firmware and may be approximate.
- **Bluetooth** — Windows must expose the battery level or allow access to the standard Bluetooth Low Energy Battery Service.

Search **Supported models.txt** in the ZIP for your model or the four characters after `PID_` in Device Manager. If a level is missing, wake the device, right-click an icon and choose **Refresh now**.

## Privacy and updates

**Battery readings stay on your PC** for up to seven days. Open **Battery history** to pause recording or clear saved data.

Automatic updates are on by default. Battery Tray checks GitHub about 15 seconds after launch and every six hours while running. The app verifies the signed update information and the downloaded file, then restarts with your settings intact. Windows checks publisher signatures separately.

- Right-click an icon → **Check for updates** to check now, or turn off **Install updates automatically**. No GitHub account is required.
- Click the update notification or open **What’s new** for release notes. The dashboard shows your installed version. GitHub’s `v6.1.0` tag corresponds to **v1.1** so older copies recognize the upgrade.
- If your copy has no updater, choose **Exit Battery Tray** and extract the latest ZIP into the existing folder once.

## Close or remove

Choose **Exit Battery Tray** from the right-click menu to quit. Run `BatteryTray.exe` to reopen it. To remove the portable app, turn off **Start with Windows**, clear history if desired, exit and delete the extracted folder.

---

Battery Tray is an independent app. Logitech does not sponsor or endorse it. Logitech and G HUB are trademarks of Logitech Europe S.A. or its affiliates.
