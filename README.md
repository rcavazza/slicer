# Slicer

A simple beat slicer that runs entirely in your browser. Drop in an audio file, cut it into slices, play them from your computer keyboard and export them as WAV.

- **One HTML file.** No dependencies, no build step, no install.
- **Local only.** Your audio is decoded and processed in the browser and is never uploaded.
- **English and Italian** interface (follows the browser language, switchable from the top bar).

## Getting started

Download or clone the repository and open `index.html` in a modern browser.

```bash
git clone https://github.com/rcavazza/slicer.git
```

If you prefer to serve it over HTTP:

```bash
cd slicer
python -m http.server 5173 --bind 127.0.0.1
```

Then open <http://127.0.0.1:5173>.

## How to use it

1. Drag an audio file onto the page, or click to choose one. The file is analysed and cut at its transients.
2. Pick a slicing mode and adjust its parameters.
3. Play the slices, then fix the cuts by hand if you need to.
4. Tick the slices you want (or none, to keep them all) and export.

## Slicing modes

| Mode | Cuts | Settings |
| --- | --- | --- |
| **Transients** | where a sound attacks: drums, loops, percussion | sensitivity, minimum distance |
| **Grid** | at regular musical intervals | BPM (with automatic detection, ÷2 and ×2), division from 1 bar to 1/32 including triplets, grid start |
| **Silence** | around sounds separated by pauses: words, phrases, staccato notes | threshold, minimum pause, minimum length, margin |
| **Steps** | into equal parts | number of slices, 1 to 1024 |
| **Manual** | wherever you decide | double-click, drag, or press <kbd>Enter</kbd> during playback |

Silence mode looks for pauses only: it is not speech recognition.

## Controls

### Keyboard

| Key | Action |
| --- | --- |
| <kbd>1</kbd>…<kbd>0</kbd>, <kbd>Q</kbd>…<kbd>P</kbd>, <kbd>A</kbd>…<kbd>L</kbd>, <kbd>Z</kbd>…<kbd>M</kbd> | Play the first 36 slices |
| <kbd>←</kbd> <kbd>→</kbd> | Play the previous or next slice |
| <kbd>Space</kbd> | Play or stop |
| <kbd>Esc</kbd> | Stop |
| <kbd>Enter</kbd> | Cut at the playhead, also while playing |
| <kbd>Del</kbd> / <kbd>Backspace</kbd> | Remove the ticked slices, or the current one |
| <kbd>Ctrl</kbd>/<kbd>⌘</kbd> + <kbd>A</kbd> | Tick all slices |
| <kbd>Ctrl</kbd>/<kbd>⌘</kbd> + <kbd>Z</kbd> | Undo |

### Mouse, on the waveform

| Gesture | Action |
| --- | --- |
| Click | Select a slice and place the cursor |
| Double-click | Add a marker, or merge two slices when on a marker |
| Drag a marker | Move a cut |
| Wheel | Zoom |
| <kbd>Shift</kbd> + wheel | Scroll |

### Playback options

- **Loop** repeats what is playing.
- **1 voice** (on by default): a new sound cuts off the previous one.
- **Snap ZX** (on by default): moves new cuts to the nearest zero crossing to avoid clicks.

## Export

- WAV in 16 bit, 24 bit (default) or 32 bit float
- Short fade at both ends of each slice (2 ms by default) and optional normalisation
- All slices, or only the ticked ones, as a ZIP archive
- The current slice as a single WAV file
- Straight to a folder, in browsers that support the File System Access API (for example Chrome and Edge)

## Supported formats

Slicer opens whatever your browser can decode, typically WAV, MP3, FLAC, OGG and M4A. Support for other formats varies between browsers.

Browsers resample audio while decoding it. To avoid that, Slicer reads the original sample rate from the file header when it can (8 to 96 kHz) and decodes at that rate; otherwise it uses the browser's default rate.

## Credits

The interface uses [IBM Plex Mono](https://github.com/IBM/plex), embedded in `index.html`. Copyright © 2017 IBM Corp. with Reserved Font Name "Plex", licensed under the [SIL Open Font License 1.1](https://openfontlicense.org).
