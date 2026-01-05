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

## Installation

Dependencies:
```bash
# Arch/CachyOS
pacman -S python-gobject gtk4 gtk4-layer-shell grim wf-recorder wl-clipboard ffmpeg
```

Install scripts:
```bash
# Make executable
chmod +x mangoshooter mangorecorder

# Move to path
sudo mv mangoshooter /usr/local/bin/
sudo mv mangorecorder /usr/local/bin/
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
