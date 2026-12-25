<div align="center">




# PollingRate Tester

### True Hardware Mouse Polling Rate & Display Sync Benchmark for macOS

Measure genuine USB & Bluetooth mouse polling rates from **125 Hz up to 8000 Hz** with nanosecond-resolution `mach_absolute_time()` timestamps, bypassing WindowServer's 60 Hz event coalescing.

<br />

<!-- Shields.io for-the-badge Badges -->
<p>
  <img src="https://img.shields.io/badge/VERSION-1.0.0-00E676?style=for-the-badge&logo=semanticrelease&logoColor=white" alt="Version 1.0.0" />
  <img src="https://img.shields.io/badge/PLATFORM-macOS_12%2B-111111?style=for-the-badge&logo=apple&logoColor=white" alt="macOS 12+" />
  <img src="https://img.shields.io/badge/ARCH-APPLE_SILICON_(arm64)-0A84FF?style=for-the-badge&logo=apple&logoColor=white" alt="Apple Silicon arm64" />
  <img src="https://img.shields.io/badge/POLLING-125_–_8000_Hz-7C4DFF?style=for-the-badge&logo=speedtest&logoColor=white" alt="125 to 8000 Hz" />
</p>
<p>
  <img src="https://img.shields.io/badge/ENGINE-IOKit_Direct_HID-00BCD4?style=for-the-badge&logo=target&logoColor=white" alt="IOKit Direct HID" />
  <img src="https://img.shields.io/badge/SIGNATURE-AD--HOC_SIGNED-26A69A?style=for-the-badge&logo=letsencrypt&logoColor=white" alt="Ad-Hoc Signed" />
  <img src="https://img.shields.io/badge/PRIVACY-ZERO_TELEMETRY-43A047?style=for-the-badge&logo=shield&logoColor=white" alt="Zero Telemetry" />
  <img src="https://img.shields.io/badge/OFFLINE-100%25_LOCAL-546E7A?style=for-the-badge&logo=wifi&logoColor=white" alt="100% Offline" />
</p>

<br />

<!-- Quick Navigation -->
<p>
  <a href="#-download">Download</a> •
  <a href="#-feature-highlights">Features</a> •
  <a href="#-why-browsers-report-60-hz">Why 60 Hz?</a> •
  <a href="#-architecture--how-it-works">How It Works</a> •
  <a href="#-security--permissions">Security</a> •
  <a href="#-sha-256-checksums">Checksums</a> •
  <a href="#-build-from-source">Build</a>
</p>

</div>

---

## 📥 Download

<div align="center">

| Asset | Type | Architecture | Min OS | Size | Download |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **PollingRateTester-macOS.zip** | GUI App (`.app`) | `arm64` (Apple Silicon) | macOS 12.0+ | `1.6 MB` | <a href="../../releases/latest"><img src="https://img.shields.io/badge/DOWNLOAD_APP-00E676?style=for-the-badge&logo=apple&logoColor=black" alt="Download App" /></a> |
| **Source Code** | `Makefile` + Obj-C | `arm64` / `x86_64` | macOS 12.0+ | `~176 KB` | <a href="#-build-from-source"><img src="https://img.shields.io/badge/BUILD_FROM_SOURCE-0A84FF?style=for-the-badge&logo=github&logoColor=white" alt="Build from Source" /></a> |

<sub>If macOS warns about an ad-hoc signed app on first launch, right-click <code>PollingRateTester.app</code> → <strong>Open</strong>, or run <code>xattr -cr PollingRateTester.app</code>.</sub>

</div>

---

## ✨ Feature Highlights

<table align="center" width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ Direct Kernel HID Capture</h3>
      Reads raw mouse reports directly via <code>IOKit / IOHIDManager</code> on a dedicated serial queue (<code>com.mouserate.hidInputQueue</code>), bypassing WindowServer completely.
    </td>
    <td width="50%" valign="top">
      <h3>🎯 Nanosecond Precision</h3>
      Calls <code>mach_absolute_time()</code> as the very first instruction in the hardware callback and merges multi-axis USB callbacks within <code>40 µs</code> for true 1:1 packet counts.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📊 Deep Statistical Analysis</h3>
      Calculates instantaneous Hz, rolling avg (128 samples), session avg, peak Hz, jitter (std dev), percentiles (<code>P50 / P90 / P95 / P99</code>), cadence <code>% &lt; 2.0 ms</code>, bursts, and gaps.
    </td>
    <td width="50%" valign="top">
      <h3>🔄 Decoupled Render & VSync</h3>
      UI rendering runs independently via <code>CVDisplayLink</code> (VSync ON) or a GCD timer (<code>60 / 120 / 240 / Unlimited</code> FPS) so slow displays never throttle measurements.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧪 3-Layer Diagnostic Mode</h3>
      Switch live between <strong>Direct HID</strong> (hardware rate), <strong>CG Event Tap</strong> (session layer), and <strong>AppKit</strong> (<code>~60 Hz</code> coalesced) to see exactly how macOS processes pointer input.
    </td>
    <td width="50%" valign="top">
      <h3>🛡️ Safe Fallback & Zero Crash</h3>
      Gracefully validates <code>IOHIDManagerOpen</code> before attaching the dispatch queue. If Input Monitoring permission is denied, the app falls back to AppKit instead of crashing.
    </td>
  </tr>
</table>

---

## 🤔 Why Browsers Report ~60 Hz

On macOS with a 60 Hz display, even a **1000 Hz gaming mouse** frequently shows:

- **Safari, Chrome, Chromium, Zen:** ~60–61 Hz
- **Opera:** ~121 Hz (internal dual animation-frame behavior)
- **AppKit `mouseMoved:` views:** ~60 Hz
- **Steam built-in browser / native games:** ~1000 Hz

### Root Cause
WindowServer composites the desktop and dispatches high-level pointer events (`NSEvent`, DOM `mousemove`, `pointerrawupdate`) synchronized to the display's VSync cycle. Even `[NSEvent setMouseCoalescingEnabled:NO]` only prevents local app-queue merging — it **cannot** bypass WindowServer.

**PollingRate Tester** solves this the same way competitive game engines and SDL2 do: by reading directly from **`IOKit / IOHIDManager`**.

---

## 🧠 Architecture & How It Works

```mermaid
flowchart LR
    HW["Mouse Hardware (USB / BT)"] --> KERNEL["macOS Kernel HID Driver"]

    KERNEL --> HID["HIDInputMonitor (IOHIDManager)"]
    KERNEL --> WS["WindowServer (Display Retrace)"]

    WS --> CGTAP["CGEventTapMonitor (CGEventTap)"]
    WS --> APPKIT["MotionCanvasView (AppKit mouseMoved)"]

    HID -->|"mach_absolute_time() on serial queue"| ENGINE["PollingEngine (os_unfair_lock)"]
    CGTAP -->|"mach_absolute_time()"| ENGINE
    APPKIT -->|"Coalesced events"| ENGINE

    DEV["DeviceManager (IOKit Registry)"] --> UI["GUI (AppDelegate) / CLI"]
    ENGINE -->|"IntervalStatistics & History"| UI
    SYNC["RenderSyncManager (CVDisplayLink / Timer)"] -->|"Decoupled UI Tick"| UI
```

### Engine Parameters & Filtering (`PollingEngine`)

| Constant / Metric | Value | Description |
| :--- | :---: | :--- |
| `ROLLING_WINDOW_SIZE` | `128` | Circular buffer for rolling average Hz and jitter (std dev) |
| `STATS_BUFFER_CAPACITY` | `1024` | Circular buffer sorted with `qsort` for `P50 / P90 / P95 / P99` |
| `MIN_INTER_PACKET_NANOS` | `40 µs` | Merges multi-axis callbacks belonging to one physical USB report |
| `MOTION_TIMEOUT_SECONDS` | `50 ms` | Pause threshold marking pointer idle and resetting rolling window |
| `MIN_PLAUSIBLE_DT` | `30 µs` | Filters duplicate noise above ~33,333 Hz |
| `MAX_PLAUSIBLE_HZ` | `15,000 Hz` | Rejects implausible instantaneous spikes |
| Burst / Gap Thresholds | `< 0.15 ms` / `> 15.0 ms` | Detects batched delivery and dropped/stalled reports |
| Coalescing Warning | `14.0–18.5 ms` P50 & `< 5% < 2ms` | Automatically warns when WindowServer locks events to ~60 Hz |
| Graph Sampling Rate | `8 ms` (~125 Hz) | Throttles history updates fed to `LiveGraphView` |

### Interval Histogram & Tier Classification

- **Histogram Bins:** `< 1.4 ms` (1000 Hz+), `1.4–2.8 ms` (500 Hz), `2.8–5.5 ms` (250 Hz), `5.5–11.0 ms` (125 Hz), `≥ 11.0 ms` (60 Hz / display sync).
- **Automatic Tiering:** `8000 Hz` (≥6000), `4000 Hz` (≥3000), `2000 Hz` (≥1500), `1000 Hz` (≥750), `500 Hz` (≥350), `250 Hz` (≥180), `125 Hz` (≥80), `60 Hz (Display Sync)` (≥45), `Low Frequency` (<45).

### Decoupled Render Loop (`RenderSyncManager`)

- Detects display refresh rate via `CGDisplayCopyDisplayMode` (fallback `120 Hz` for dynamic ProMotion displays).
- **VSync ON:** Runs on **`CVDisplayLink`**.
- **VSync OFF:** Uses a GCD timer on `com.mouserate.renderSync` targeting `60`, `120`, `240`, or `Unlimited` (`1 ms` tick ≈ 1000 FPS).
- Actual render FPS and frame time are smoothed over a 64-frame circular window.

---

## 🔒 Security & Permissions

| Layer / Property | Status | Technical Details |
| :--- | :---: | :--- |
| **Network Access** | ❌ None | 100% offline. No sockets, no HTTP calls, no telemetry, no analytics. |
| **Keystroke Capture** | ❌ None | Filters strictly for `kHIDUsage_GD_X`, `kHIDUsage_GD_Y`, and `kHIDPage_Button`. |
| **Event Injection** | ❌ None | `CGEventTap` uses `kCGEventTapOptionListenOnly` (read-only passive tap). |
| **Data Persistence** | ❌ None | All metrics live in memory only and clear on reset or quit. |
| **Code Signature** | ✅ Ad-Hoc Signed | Verified with `codesign --verify --deep --strict` (`Makefile` signs every build). |
| **Input Monitoring** | ⚙️ Optional (Direct HID) | Needed on modern macOS for `IOHIDManagerOpen`. Falls back safely to AppKit if denied. |
| **Accessibility** | ⚙️ Optional (CGEventTap) | Needed only when switching to `CG Event Tap` diagnostic mode. |

### Permission Comparison Matrix

| Input Mode | Layer | Rate on 60 Hz Display | Required Permission |
| :--- | :--- | :---: | :--- |
| **Direct HID** | `IOKit` / `IOHIDManager` | **125 – 8000 Hz (True Hardware)** | `Privacy & Security → Input Monitoring` |
| **CG Event Tap** | `CoreGraphics` Session Tap | Display / OS Throttled | `Privacy & Security → Accessibility` |
| **AppKit** | Cocoa `NSTrackingArea` | **~60 Hz (Coalesced)** | None |

---

## 💻 CLI Usage

```bash
# Default Direct Kernel HID benchmark (uncoalesced hardware reports)
./build/pollingrate-tester --source hid

# Compare against CoreGraphics Session Event Tap (requires Accessibility)
./build/pollingrate-tester --source cgtap

# Compare against AppKit Cocoa events
./build/pollingrate-tester --source appkit

# Disable VSync and target 240 FPS render loop
./build/pollingrate-tester --source hid --vsync off --fps 240

# Show help
./build/pollingrate-tester --help
```

| Flag | Options | Default | Description |
| :--- | :--- | :---: | :--- |
| `--source` | `hid` \| `cgtap` (`tap`) \| `appkit` | `hid` | Input capture layer |
| `--vsync` | `on` \| `1` \| `yes` \| `off` | `on` | Toggle `CVDisplayLink` VSync |
| `--fps` | `60` \| `120` \| `240` \| `unlimited` | `120` | Render target when VSync is off |
| `-h`, `--help` | — | — | Show usage help |

Press **`Ctrl+C`** to stop and print the formatted benchmark summary report.

---

## 🔐 SHA-256 Checksums

Verify downloaded binaries with `shasum -a 256 <file>`:

| File | SHA-256 |
| :--- | :--- |
| `PollingRateTester-macOS.zip` | `f5d0183b5488283f2c3fb2c3e51af94528b75e4398080e11a4dcd2db5a9322da` |
| `pollingrate-tester` (CLI binary) | `aeaff0d3782e7733f92d5f6147c5b4a130cf8c42a005a5d6a06702a2cf01ba75` |

```bash
shasum -a 256 PollingRateTester-macOS.zip
# Expected: f5d0183b5488283f2c3fb2c3e51af94528b75e4398080e11a4dcd2db5a9322da
```

---

## 🩹 Troubleshooting

| Issue | Fix |
| :--- | :--- |
| App falls back to `AppKit` (~60 Hz) | Enable **PollingRate Tester** in `System Settings → Privacy & Security → Input Monitoring`, then relaunch. |
| macOS blocks opening downloaded app | Right-click `PollingRateTester.app` → **Open**, or run `xattr -cr PollingRateTester.app`. |
| Binary lost execute permission | Always archive with `ditto` / `zip -r -y`, or fix via `chmod +x PollingRateTester.app/Contents/MacOS/PollingRateTester`. |
| `CG Event Tap` fails to start | Enable **PollingRate Tester** in `System Settings → Privacy & Security → Accessibility`. |
| High jitter or bursts on wireless mouse | Connect receiver directly to a USB port close to the mouse and inspect the **Burst / Gap** counters. |

---

<div align="center">
  <sub>Designed by <strong>Hirbod</strong> · Built natively in Objective-C for macOS</sub>
</div>
