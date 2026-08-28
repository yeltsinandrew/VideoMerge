# VideoMerge GUI

A simple, user-friendly desktop tool for merging video files.

## Overview

Cameras, dashcams and recorders often save a single continuous recording as a
series of separate video files. Once those files are copied off the device,
their original order is easy to lose — filenames rarely reflect it, and working
out which clip continues from which usually means opening them one by one.

VideoMerge GUI takes care of that. Point it at a folder of clips and it
determines which files belong to the same recording and the order they run in,
then arranges them into clearly numbered folders that are ready to use in any
video editor.

## Features

- **Automatic ordering** — works out which clips belong together and puts them
  in the right sequence.
- **Handles multiple recordings** — a folder containing several separate takes
  is fine; each is arranged separately.
- **Originals are never modified** — files are only ever copied, so your source
  folder is left exactly as it was.
- **Clear, predictable output** — results are written to numbered folders with
  numbered files, so they sort correctly everywhere.
- **Summary report** — each run writes a plain-text summary mapping every
  output file back to the original it came from.
- **Safe re-runs** — existing results are never silently overwritten.
- **Simple interface** — pick two folders and click; progress is shown as it
  works, and it can be cancelled at any time.

Typical output:

```
your-output-folder/
├── sequence001/  video001.mp4, video002.mp4, video003.mp4
├── sequence002/  video001.mp4, video002.mp4
└── _sequence_report.txt
```

## Getting Started

1. Download **[`VideoMerge GUI.exe`](releases/1.2.0/VideoMerge%20GUI.exe)**
   from the `releases/1.2.0/` folder. There is nothing to install.
2. Run it.
3. Choose the folder containing your clips, and a folder for the results.
4. Click **Detect sequences**, review what was found, then click **Organize**.

Larger folders and longer clips take longer to process. Progress is displayed
throughout.

## System Requirements

- Windows 10 or 11 (64-bit)
- Free disk space on the destination drive sufficient for a copy of the clips
  being arranged

## Support

For assistance, please contact your supplier.
