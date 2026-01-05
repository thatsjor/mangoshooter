# MangoShooter & MangoRecorder

A pair of screenshot and screen recording tools for MangoWC.

- **mangoshooter**: Screenshot tool with area/monitor selection and active monitor detection.
- **mangorecorder**: Video recording tool with post-process cropping and active monitor detection.

## Features

### MangoShooter
- **Area mode**: Captures the active monitor, then shows a frozen-image overlay for region selection.
- **Monitor mode**: Instantly captures the active monitor.
- **Auto Clipboard**: Copies PNG to clipboard.
- **File Saving**: Optional saving with `-s`.
- **Logic**: Uses `mmsg -g -o` to detect active monitor, then `grim` to capture.

### MangoRecorder
- **Active Monitor Recording**: Records the active monitor using `wf-recorder`.
- **Duration**: Mandatory duration in seconds (`-sec <1-60>`).
- **Post-Process Cropping**: Shows the first frame of the recording to let you crop the video.
- **Right-Click Pass-Through**: Right-click the overlay to save the full video without cropping.
- **Auto-Save**: Saves video and copies file URI to clipboard.
- **Safe Termination**: Uses SIGINT to cleanly stop recording and ensure valid MP4 files.

## Requirements

### Core Dependencies
- **Python 3.10+**
- **GTK4**
- **GTK4 Layer Shell** (`gtk4-layer-shell`)
- **PyGObject** (`python-gobject`)

### Tools
- **grim**: For screen capture (MangoShooter)
- **wf-recorder**: For screen recording (MangoRecorder)
- **mmsg**: MangoWC IPC tool (REQUIRED for active monitor detection)
- **wl-clipboard**: For clipboard integration (`wl-copy`)
- **ffmpeg**: For video post-processing/cropping (MangoRecorder)
- **wlr-randr**: Fallback monitor detection

## Installation

### Arch / CachyOS
```bash
sudo pacman -S python-gobject gtk4 gtk4-layer-shell grim wf-recorder wl-clipboard ffmpeg wlr-randr
```

### Install Scripts
```bash
# Clone the repository
git clone https://github.com/thatsjor/mangoshooter.git
cd mangoshooter

# Make executable (should be already)
chmod +x mangoshooter mangorecorder

# Move to path
sudo cp mangoshooter /usr/local/bin/
sudo cp mangorecorder /usr/local/bin/
```

## Usage

### Screenshots

```bash
# Area selection (active monitor)
mangoshooter area

# Full monitor capture (active monitor)
mangoshooter monitor

# Save to file + clipboard
mangoshooter area -s
mangoshooter monitor -s
```

### Recording

```bash
# Record active monitor for 5 seconds
mangorecorder -sec 5
```

## Configuration

Create `~/.config/mangoshooter/config`:

```ini
# Default paths
save_path_shooter = ~/Pictures/screenshots
save_path_recorder = ~/Videos/screenvids
```
