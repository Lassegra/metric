<div align="center">

<img src="assets/app-icon.png" width="124" alt="Metric app icon">

# Metric Cycling

**Metric** is a native macOS cockpit for structured indoor cycling.<br>
Calm typography, high contrast, and effortless sensor control — built for monitors and projectors.

<br>

<a href="https://github.com/Lassegra/metric/releases/latest/download/Metric.dmg">
  <img src="assets/download-button.png" width="212" alt="Download Metric for macOS">
</a>

<p>
  <a href="https://github.com/Lassegra/metric/releases/tag/v1.5.0"><strong>Version 1.5.0</strong></a>
  &nbsp;·&nbsp;
  macOS 14+
  &nbsp;·&nbsp;
  Apple Silicon & Intel
  &nbsp;·&nbsp;
  <a href="https://github.com/Lassegra/metric/releases">ZIP & Checksums</a>
</p>

<br>

<img src="screenshots/v1.5.0/ride-1920.png" width="100%" alt="Metric live cockpit workout view">

</div>

<br>

## Built Around Your Setup

Metric enables **ERG Control** (`FTMS`) by default for hands-free structured workouts and **Zen Mode** — or switch ERG off in Settings to ride alongside your bike computer as a distraction-free display companion, with optional automatic **TCX Export** to your `Downloads` folder.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="screenshots/v1.5.0/home-1280.png" width="100%" alt="Home and workout profile preview">
      <p><strong>Plan & Preview</strong><br>
      Inspect grouped workout phases, collapsed repeat rounds, interactive profile charts, IF/TSS estimates, and one-click <strong>Copy</strong> for training partners.</p>
    </td>
    <td width="50%" valign="top">
      <img src="screenshots/v1.5.0/sensors-click.png" width="100%" alt="Bluetooth sensors, ERG control, and handlebar remotes">
      <p><strong>Sensors, ERG & Remotes</strong><br>
      Pair smart trainers (<code>FTMS</code> / <code>Cycling Power</code>), heart rate straps, and compatible Bluetooth handlebar remotes with live button feedback and per-controller <strong>Button Mapping</strong> right inside Sensors.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="screenshots/v1.5.0/ride-sync.png" width="100%" alt="Synchronized whole-minute start overlay">
      <p><strong>Train Together with Sync :00</strong><br>
      Share the workout text with <strong>Copy</strong>, paste it on both Macs, and start at the exact same second using system clock time — no accounts needed.</p>
    </td>
    <td width="50%" valign="top">
      <img src="screenshots/v1.5.0/summary-1440.png" width="100%" alt="Post-ride analytics and TCX export summary">
      <p><strong>Honest Post-Ride Summary</strong><br>
      Review Duration, Avg Power, NP, IF, TSS, target accuracy, time in zones, and export clean <code>Metric_*.tcx</code> files to <code>Downloads</code>.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="screenshots/v1.5.0/zen-1440.png" width="100%" alt="Zen Mode closed-loop heart-rate Zone 2 view">
      <p><strong>Zen Mode (Heart-Rate Zone 2)</strong><br>
      Open-ended aerobic riding in a warm daylight layout: closed-loop FTMS ERG control gently adjusts watts to hold your target heart rate steady without overshoot.</p>
    </td>
    <td width="50%" valign="top">
      <img src="screenshots/v1.5.0/zen-summary-1440.png" width="100%" alt="Zen post-ride summary with aerobic drift and HR equilibrium">
      <p><strong>Zen Aerobic Summary</strong><br>
      Inspect synchronized heart-rate and power trajectories, time in target HR band (<code>±3 bpm</code>), Pw:HR cardiac drift, total work (<code>kJ</code>), and export to TCX.</p>
    </td>
  </tr>
</table>

<br>

## Highlights

- **Adaptive Landscape & Portrait Cockpit** — Matte high-contrast telemetry (`Power`, `Cadence`, `Heart Rate`) with `SF Pro Expanded` typography, calibrated target gauges, subtle interval-transition zone glow, always-accessible top-right **End** button (with confirmation), and responsive layouts from narrow portrait windows up to full-screen projectors.
- **Zen Mode (Heart-Rate Zone 2)** — Open-ended aerobic riding in a calm daylight paper view (`Zen` button in the header): closed-loop FTMS ERG control smoothly modulates resistance to hold your target heart rate (`±1 bpm` controls), with live cadence (`rpm`), Trainer / HR / Handlebar Remote status pills, and a dedicated summary for work (`kJ`), time in HR band, and Pw:HR aerobic drift.
- **Inline Local Workout Studio (`⌘ N`)** — Build and edit custom workouts directly inside the main workspace with a live profile chart, IF/TSS metrics, parser notices, stacked vertical interval breakdown, 12 built-in templates, and `.txt` / clipboard import. Everything stays local on your Mac.
- **Live Workout Intensity (`50%`–`150%`)** — Dial target watts up or down in `±5%` steps mid-ride from the cockpit bar, keyboard (`↑` / `↓`, `0` to reset), or a mapped handlebar remote button without interrupting ERG control.
- **Optional Intervals.icu Sync** — Quietly tucked in the background; add a personal API key in **Settings (`⌘ ,`)** whenever you want scheduled workouts (today + 6 days) and Ride FTP synced automatically via read-only HTTPS GET calls (key stored exclusively in the **macOS Keychain**).
- **1-Click In-App Updates** — Checks GitHub Releases automatically (or via **Metric → Check for Updates …**) and lets you **Install & Relaunch** directly in-app using SHA-256 verified `Metric.zip` bundles (with `Metric.dmg` download always available as a fallback).
- **Keep Your Bike Computer Connected** — Many trainers and straps allow only one or two concurrent Bluetooth connections. Pair your bike computer over **ANT+** whenever available so Bluetooth stays free for your Mac.

<br>

## Installing

1. Click **[Download Metric](https://github.com/Lassegra/metric/releases/latest/download/Metric.dmg)**, open **`Metric.dmg`**, and drag **`Metric`** into **`Applications`** *(or download `Metric.zip` under [Releases](https://github.com/Lassegra/metric/releases))*.
2. **First launch:** Because Metric is distributed directly outside the Mac App Store (ad-hoc signed without a paid Apple Developer certificate), open **System Settings → Privacy & Security** → scroll down → click **Open Anyway** next to *"Metric" was blocked*.
   ```bash
   xattr -dr com.apple.quarantine "/Applications/Metric.app"
   ```
3. Click **Allow** when macOS asks for **Bluetooth** permission.

<br>

<details>
<summary><strong>Keyboard Shortcuts & Workout Syntax</strong></summary>

<br>

| Shortcut | Action | | Shortcut | Action |
|---|---|---|---|---|
| `Space` | Pause / Resume | | `⌘ ↩` | Start workout |
| `←` / `→` | Previous / Next step | | `F` or `⌃⌘F` | Fullscreen |
| `↑` / `↓` | Intensity `+5%` / `−5%` | | `M` | Sound on / off |
| `0` | Reset intensity (`100%`) | | `⌘ B` | Sensors |
| `+` / `−` | Jump 5 s forward / back | | `⌘ ,` | Settings |
| `Esc` | Pause | | `?` | Shortcuts overview |
| `⌘ .` | End workout | | | |

<br>

```text
Warmup
- 10m ramp 50-75% 85rpm

Sweetspot
3x
- 10m 90% 88rpm
- 4m 55% 90rpm

Cooldown
- 6m ramp 60-45% 85rpm
```

</details>

---

<div align="center">

**Privacy:** No accounts, no tracking, no analytics.<br>
[Release Notes](CHANGELOG.md) &nbsp;·&nbsp; [All Releases](https://github.com/Lassegra/metric/releases) &nbsp;·&nbsp; [License](LICENSE)

<sub>© 2026 Lasse Grabenhenrich. All rights reserved. Official releases may be downloaded for personal use; modification or redistribution is not permitted.</sub>

</div>
