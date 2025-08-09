# Image Smart Browser

Image Smart Browser is a PySide6 desktop utility that allows users to scan folders for images, filter them in real time, preview thumbnails, and perform common file actions such as open, copy, or delete.

## Key Features
- Folder picker with recursive background scan
- Real-time filtering with match counts
- Empty-state display when no results match the filter
- List or icon view with live thumbnails
- Multi-selection with Ctrl/Shift
- Context menu: **Open**, **Copy Path**, **Delete** (with confirmation)
- Keyboard shortcuts: **Enter** (open), **Ctrl+C** (copy), **Delete** (remove)
- Remembers last folder, filter, and window size/position
- Cross-platform: Windows, macOS, Linux

## Requirements
- Python 3.8 or newer
- PySide6 (preferred) or PySide2 (for Nuke/Maya compatibility)

## Quick Start
```bash
git clone https://github.com/Chilanguiux/Image_smart_finder.git
cd Image_smart_finder
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
.venv\Scripts\activate     # Windows
pip install -r requirements.txt
python image_finder.py
```

### Usage

## Folder Scanning
- Click the **Browse** button to select a folder
- The app will scan for supported image formats:
  `.jpg`, `.jpeg`, `.png`, `.bmp`, `.gif`, `.tiff`, `.webp`, `.heic`

## Filtering
- Type any text in the filter bar to instantly filter results
- The counter shows **matches / total files**

## Context Menu
Right-click on any file(s) to:
- **Open**: Launch with the default system viewer
- **Copy Path(s)**: Copy absolute file paths to clipboard
- **Delete**: Permanently remove file(s) (confirmation dialog)

## Keyboard Shortcuts
- **Enter**: Open selected file
- **Ctrl+C**: Copy selected file paths
- **Delete**: Remove selected files