[Back to the README](../README.md)

# Guide and API

## Install

You need ffmpeg (which includes ffprobe) on your PATH:

| System | Command |
|---|---|
| Debian / Ubuntu | `sudo apt install ffmpeg` |
| macOS | `brew install ffmpeg` |
| Windows | `winget install ffmpeg` |
| conda | `conda install -c conda-forge ffmpeg` |

Then install the library from GitHub:

```bash
pip install git+https://github.com/NatLee/ffmpeg-video-writter-with-python
```

Or copy [`ffmpeg_video_writer.py`](../ffmpeg_video_writer.py) into your project. It is a single file
and only needs numpy.

## Quick start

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

That's it. The `with` block closes the file, and if ffmpeg failed, closing raises `FFmpegError`
with ffmpeg's own message. [`examples/quick_start.py`](../examples/quick_start.py) draws a round
ball and also makes this GIF:

<p align="center"><img src="images/bouncing_ball.gif" alt="A yellow ball bouncing across a dark gradient, written by examples/quick_start.py" width="320"></p>

## Examples

### Frames from OpenCV (BGR)

OpenCV stores colours as blue, green, red. Say so, or every face in your video turns blue:

```python
import cv2
from ffmpeg_video_writer import VideoWriter

capture = cv2.VideoCapture("bouncing_ball.mp4")
with VideoWriter("gray_edges.mp4", fps=30, pixel_format="bgr24") as video:
    while True:
        ok, frame = capture.read()
        if not ok:
            break
        edges = cv2.Canny(frame, 100, 200)
        video.write(cv2.cvtColor(edges, cv2.COLOR_GRAY2BGR))
capture.release()
```

Other frame layouts: `"rgb24"` (the default: numpy, Pillow, imageio, matplotlib), `"rgba"`,
`"bgra"` and `"gray"` (a plain `height x width` array works).

### Read a video, change it, keep the sound

`VideoReader` gives you the frames of a file as numpy arrays (RGB by default, and writable, so
you can draw on them). `audio=` copies the soundtrack of another file into the output.

```python
from ffmpeg_video_writer import VideoReader, VideoWriter

with VideoReader("input.mp4") as reader, VideoWriter(
    "inverted.mp4", fps=reader.fps, audio="input.mp4"
) as writer:
    print(f"{reader.width}x{reader.height}, about {reader.frame_count} frames")
    for frame in reader:
        writer.write(255 - frame)
```

Pass `fps=` to `VideoReader` to resample (for example `VideoReader("input.mp4", fps=10)`).

### Quality, size and codec

```python
from ffmpeg_video_writer import VideoWriter

VideoWriter("small.mp4", fps=30, crf=28)                  # x264 quality: 18 ≈ lossless, 23 default, 28 small
VideoWriter("fixed_rate.mp4", fps=30, bitrate="2M")       # target bitrate instead of crf
VideoWriter("smaller.mp4", fps=30, codec="libx265", crf=28, output_args=["-tag:v", "hvc1"])
VideoWriter("web.mp4", fps=30, output_args=["-preset", "slow", "-movflags", "+faststart"])
VideoWriter("ffmpeg_decides.avi", fps=30, codec=None, output_pixel_format=None)
```

`output_args` goes straight to ffmpeg, so any output option works there. Odd frame sizes are
padded with one black row or column (yuv420p needs even sizes); `pad_to_even=False` turns that
off, and `writer.output_size` tells you what was stored.

### A GIF for your README

```python
from ffmpeg_video_writer import to_gif

to_gif("bouncing_ball.mp4", "bouncing_ball.gif", fps=15, width=320)
```

`to_gif` builds a colour palette from the video first, so GIFs look clean and stay small.

### Check a file

```python
from ffmpeg_video_writer import probe

info = probe("bouncing_ball.mp4")
print(info.width, info.height, info.fps, info.frames, info.codec, info.pixel_format)
# 640 360 30.0 90 h264 yuv420p
```

## API

| Name | What it does |
|---|---|
| `VideoWriter(path, fps=30, *, size=None, pixel_format="rgb24", codec="libx264", crf=None, bitrate=None, output_pixel_format="yuv420p", pad_to_even=True, audio=None, output_args=(), ffmpeg="ffmpeg")` | `write(frame)`, `close()`, `with`; `size`, `output_size`, `frames_written`, `command` |
| `VideoReader(path, fps=None, *, pixel_format="rgb24", ffmpeg="ffmpeg")` | `read()` (None at the end), iteration, `close()`, `with`; `width`, `height`, `fps`, `frame_count`, `info` |
| `probe(path, *, ffmpeg="ffmpeg")` | `VideoInfo(width, height, fps, duration, frames, codec, pixel_format, has_audio)` |
| `to_gif(src, dst, *, fps=None, width=None, ffmpeg="ffmpeg")` | Palette-based GIF; returns `dst` |
| `FrameError` (a `ValueError`) | The frame doesn't fit: shape, size, channels or dtype |
| `FFmpegError` (a `RuntimeError`) | ffmpeg or ffprobe failed; has `.returncode`, `.stderr`, `.cmd` |
| `FFmpegNotFoundError` (an `FFmpegError`) | ffmpeg or ffprobe is not installed |

Every function takes `ffmpeg="/path/to/ffmpeg"` if ffmpeg is not on your PATH; ffprobe is looked
up in the same folder.
