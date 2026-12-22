<p align="center"><img src="docs/images/cover.png" alt="ffmpeg-video-writter: numpy frames are checked, piped into ffmpeg and saved as H.264; a bad frame raises FrameError and an ffmpeg failure raises FFmpegError" width="100%"></p>

# FFmpeg Video Writter with Python

[![CI](https://github.com/NatLee/ffmpeg-video-writter-with-python/actions/workflows/ci.yml/badge.svg)](https://github.com/NatLee/ffmpeg-video-writter-with-python/actions/workflows/ci.yml)
[![Python 3.8+](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![ffmpeg 5.1+](https://img.shields.io/badge/ffmpeg-5.1%2B-green.svg)](https://ffmpeg.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

Write numpy frames to a video with ffmpeg, and get a real Python error when something is wrong. If your last video came out empty, black or garbled and nothing told you why, this is for you.

The library checks every frame before it reaches ffmpeg, keeps ffmpeg's error log, and raises an exception that says what happened and how to fix it. It is one file, and the only dependency is numpy.

## Quick start

You need ffmpeg on your PATH (`sudo apt install ffmpeg`, `brew install ffmpeg` or `winget install ffmpeg`). Then:

```bash
pip install git+https://github.com/NatLee/ffmpeg-video-writter-with-python
```

```python
import numpy as np
from ffmpeg_video_writer import VideoWriter

with VideoWriter("bouncing_ball.mp4", fps=30) as video:  # H.264 + yuv420p: plays everywhere
    for i in range(90):
        frame = np.zeros((360, 640, 3), np.uint8)       # height x width x RGB, uint8
        x = 40 + abs((i * 2 / 30) % 2 - 1) * 560
        frame[160:200, int(x) - 20:int(x) + 20] = (255, 196, 0)
        video.write(frame)
```

Or copy [`ffmpeg_video_writer.py`](ffmpeg_video_writer.py) into your project.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/bouncing_ball.gif" alt="A yellow ball bouncing across a dark gradient, written by examples/quick_start.py" width="100%">
      <br><b>Write</b><br>A video and a GIF from numpy frames (<a href="examples/quick_start.py">example</a>)
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/draw_rectangles.gif" alt="The bouncing ball video at half size with a random rectangle drawn on every frame" width="100%">
      <br><b>Read, change, write</b><br>The same video at half size, with rectangles drawn on it (<a href="examples/draw_rectangles.py">example</a>)
    </td>
  </tr>
</table>

## When something is wrong

Change the frame size halfway through, and instead of a broken file you get this:

```text
FrameError: frame 1 is 640x480 but this video is 640x360 (set by the first frame). Every frame
must have the same size; resize or crop it to 640x360 first.
```

A bad frame is refused before anything is sent, so the video so far stays intact.

| It also takes care of | How |
|---|---|
| **Float frames** | Explains how to convert them, instead of writing a black video |
| **Colour order** | `pixel_format="bgr24"` for OpenCV frames, so faces don't turn blue |
| **Files that won't play** | Stores yuv420p, which browsers, QuickTime and phones can open |
| **Odd sizes** | Pads by one pixel instead of stopping |
| **Sound** | `audio=` copies the soundtrack of another file |
| **ffmpeg quitting** | Raises `FFmpegError` with ffmpeg's own message |
| **Reading, GIFs, file info** | `VideoReader`, `to_gif` and `probe` |

## Documentation

| Document | What's in it |
|---|---|
| [Guide and API](docs/guide.md) | Installing, OpenCV frames, reading and keeping the sound, quality and codecs, GIFs, every function |
| [Errors and pitfalls](docs/errors-and-pitfalls.md) | What each error looks like, and why ffmpeg fails quietly on its own |
| [Upgrading](docs/upgrading.md) | `FFmpegVideoWritter` from 2020 still works; what changed underneath |
| [Development](docs/development.md) | How it works inside, and running the tests |

## License

[MIT](LICENSE)
