# MediaFlow

A lightweight, reliable, and completely offline desktop utility designed to monitor user-configured camera import folders and automatically convert imported media into phone-compatible formats.

---

## Features

- **Automated Folder Monitoring**: Uses event-driven filesystem monitoring (`fsnotify`) with periodic reconciliation scans to catch new camera imports.
- **File Stability Detection**: Detects ongoing camera or SD card transfers over USB, holding processing until files are completely written.
- **Universal Video Transcoding**: Automatically converts camera videos (AVI, MOV, AVCHD MTS/M2TS, MKV, WebM, MPEG) into Faststart H.264 MP4 with AAC audio for smooth playback on any mobile device.
- **Smart MP4 Passthrough**: Inspects existing `.mp4` camera recordings via FFprobe; if already encoded in standard H.264 + AAC, skips re-encoding to save hours of processing time and preserve original quality.
- **Standard Image Conversion**: Converts PNG, BMP, TIFF, and GIF (first frame) into high-quality JPEG (default 92%).
- **Camera RAW Development**: Supports Canon (`.cr2`, `.cr3`), Nikon (`.nef`), Sony (`.arw`), Fujifilm (`.raf`), and Adobe (`.dng`) with camera preview extraction and EXIF orientation preservation.
- **Camera 10-bit HEIF/HIF Support**: Converts camera 10-bit HEIF files (Sony, Canon, Nikon) and iPhone HEIC into JPEG.
- **Stateless Filesystem Deduplication**: Automatically skips files that have already been converted in the `Converted/` directory, eliminating database corruption risks.
- **Collision Protection**: Automatically prevents overwriting by appending `_1`, `_2` suffixes if identical file names exist.
- **Safe Staging**: Writes output to temporary files and atomically renames them only after verification. Originals are **never** modified or deleted.
- **Background System Tray Operation (Windows)**: Closing the main window hides it to the Windows notification area (`window.Hide()`), allowing conversion to continue in the background.

---

## Supported Formats

| Category | Input Formats | Converted Output |
|---|---|---|
| **Videos** | AVI, QuickTime MOV, AVCHD (.mts, .m2ts), Matroska MKV, WebM, MPEG (.mpg, .mpeg), MP4 | **H.264 MP4** (`yuv420p`, AAC audio, Faststart) |
| **Standard Images** | JPEG (passthrough), PNG, BMP, TIFF (.tif, .tiff), GIF (first frame) | **JPEG** (92% quality, orientation preserved) |
| **Camera RAW** | Canon CR2, Canon CR3, Nikon NEF, Sony ARW, Fujifilm RAF, Adobe DNG | **JPEG** (camera preview extraction + LibRaw fallback) |
| **HEIC / HIF** | Apple HEIC, Sony 10-bit HIF, Canon 10-bit HIF, Nikon 10-bit HIF | **JPEG** (libheif + FFmpeg fallback) |

---

## Windows Installation Guide (Step-by-Step for End Users)

Anyone can download and run MediaFlow on **Windows 10 or Windows 11 (64-bit)** without installing Go, Node.js, or FFmpeg separately.

### Step 1: Check System Requirements
- **OS**: Windows 10 (64-bit) or Windows 11 (64-bit).
- **Microsoft Edge WebView2 Runtime**: Pre-installed on Windows 11 and most updated Windows 10 PCs. If MediaFlow asks for WebView2 on launch, download and install the **Evergreen Standalone Installer** from [Microsoft Edge WebView2](https://developer.microsoft.com/en-us/microsoft-edge/webview2/).

### Step 2: Download the Release Bundle
1. Go to the public **[MediaFlow Releases](https://github.com/mukkss/MediaFlow/releases)** page on GitHub.
2. Under the latest release (e.g., `v1.0.0`), scroll to **Assets** and download **`MediaFlow-v1.0.0-windows-x64.zip`**.
   > This single zip includes `MediaFlow.exe`, `ffmpeg.exe`, and `ffprobe.exe` — everything needed to run offline.

### Step 3: Extract the Zip File
1. Open your **Downloads** folder and locate `MediaFlow-v1.0.0-windows-x64.zip`.
2. Right-click the `.zip` file and select **Extract All...**.
3. Choose a permanent location (for example, `C:\MediaFlow\` or `Documents\MediaFlow\`) and click **Extract**.
4. Open the extracted `MediaFlow_bundle` folder. Verify that `MediaFlow.exe`, `ffmpeg.exe`, and `ffprobe.exe` are all in the same folder (keep them together).

### Step 4: Launch MediaFlow (First-Run SmartScreen Prompt)
1. Double-click **`MediaFlow.exe`** inside the extracted folder.
2. Because the binary is not signed with a paid commercial code-signing certificate, Windows Defender SmartScreen may show a **"Windows protected your PC"** popup on the first launch:
   - Click **More info**
   - Click **Run anyway**
3. The MediaFlow desktop window will open, and a MediaFlow icon will appear in your **Windows System Tray** (bottom-right notification area).

### Step 5: Add a Watch Folder & Start Converting
1. In the MediaFlow window, click **Add Folder** and select the folder where you copy or import your camera photos/videos (or an SD card import folder).
2. Drop or copy your camera files into that folder. MediaFlow automatically waits until file transfers finish, converts videos to mobile-ready **H.264 MP4** and RAW/HEIC/PNG/TIFF images to **JPEG**, and saves the results in a **`Converted/`** subfolder inside your watched folder.
3. Your original files are **never modified or deleted**.
4. **Background Mode**: Clicking the window's **X** (Close) button hides MediaFlow to the System Tray so conversions keep running in the background. Right-click the tray icon to **Open** the window again or **Quit** the app completely.

### Step 6 (Optional): Desktop Shortcut & Run on Windows Startup
- **Desktop Shortcut**: Right-click `MediaFlow.exe` -> **Show more options** (Windows 11) -> **Send to** -> **Desktop (create shortcut)**.
- **Start Automatically with Windows**:
  1. Press `Win + R`, type `shell:startup`, and press **Enter**.
  2. Copy your `MediaFlow.exe` shortcut into the Startup folder that opens.

---

## Building from Source & Creating the Windows Installer (Developers)

If you want to build the binaries from source or package a traditional Windows setup wizard (`MediaFlow_Setup_1.0.0.exe`):

### Prerequisites on Windows:
- **Go 1.26+**: [golang.org](https://go.dev/dl/)
- **Node.js 18+**: [nodejs.org](https://nodejs.org/)
- **Inno Setup 6+**: [jrsoftware.org/isdl.php](https://jrsoftware.org/isdl.php)
- **FFmpeg 7.1 LGPL Static Build**: Download `ffmpeg-n7.1-latest-win64-lgpl-7.1.zip` from [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds/releases).

### Step-by-Step Build on Windows:

1. **Clone the public repository**:
   ```cmd
   git clone https://github.com/mukkss/MediaFlow.git
   cd MediaFlow
   ```

2. **Place FFmpeg in resources**:
   Extract `ffmpeg.exe` and `ffprobe.exe` into:
   ```text
   MediaFlow\resources\ffmpeg\ffmpeg.exe
   MediaFlow\resources\ffmpeg\ffprobe.exe
   ```

3. **Run the automated build script**:
   Open PowerShell and run:
   ```powershell
   .\build\build.ps1
   ```
   *This automatically installs frontend packages, compiles Svelte via Vite, compiles `MediaFlow.exe`, and invokes Inno Setup (`ISCC.exe`).*

4. **Run the Installer**:
   The installer package will be output to:
   ```text
   bin\MediaFlow_Setup_1.0.0.exe
   ```
   Run `MediaFlow_Setup_1.0.0.exe` to install MediaFlow with Start Menu integration, optional desktop icon, and optional startup registration.

---

## How to Run on Linux (CLI Engine)

On Linux (Pop!_OS/Ubuntu), MediaFlow runs in **CLI Engine mode**.

### 1. Test the Pre-built CLI Binary

A compiled 64-bit Linux binary is located in `bin/mediaflow` (or downloadable from GitHub Releases). Run:

```bash
# Display help and options
./bin/mediaflow -help
```

### 2. Start Monitoring a Camera Folder

```bash
# Monitor a folder and output converted files to <path>/Converted
./bin/mediaflow -input ~/Pictures/Camera_Import

# Specify custom output folder, worker concurrency, and quality
./bin/mediaflow -input ~/Pictures/Camera_Import -output ~/Pictures/Phone_Ready -workers 4 -crf 20 -quality 95
```

### 3. Build from Source

```bash
# Run all unit and integration tests
make test

# Recompile the Linux CLI binary
make build-cli
```

---

## Configuration & Logs

User settings are saved in standard JSON format:
- **Windows**: `%APPDATA%\MediaFlow\config.json`
- **Linux**: `~/.config/MediaFlow/config.json`

Log files are automatically rotated (10 MB cap with 3 backups):
- **Windows**: `%APPDATA%\MediaFlow\logs\mediaflow.log`
- **Linux**: `~/.config/MediaFlow/logs/mediaflow.log`

---

## Third-Party Licensing

- MediaFlow is licensed under the MIT License.
- Video transcoding utilizes external `ffmpeg.exe` and `ffprobe.exe` binaries distributed under the **GNU Lesser General Public License (LGPL)**. MediaFlow communicates with FFmpeg strictly across standard operating system process boundaries. See [`resources/licenses/FFMPEG_LICENSE_COMPLIANCE.md`](resources/licenses/FFMPEG_LICENSE_COMPLIANCE.md) for full compliance details.
