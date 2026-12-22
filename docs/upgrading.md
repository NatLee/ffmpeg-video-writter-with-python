[Back to the README](../README.md)

# Upgrading from FFmpegVideoWritter

The original class still works, with the same arguments and methods:

```python
from FFmpegVideoWritter import FFmpegVideoWritter

ffvw = FFmpegVideoWritter("input.mp4", "result.mp4")  # fps=27 by default
while True:
    frame = ffvw.get_frame()  # RGB numpy array, None at the end
    if frame is None:
        break
    ffvw.write(frame[::2, ::2])  # half size
ffvw.close()
ffvw.output_to_gif()  # result.mp4.gif
```

It now runs on `VideoReader` and `VideoWriter`, so it raises the same clear errors, and it no
longer has the bugs of the 2020 version: the output plays at the requested fps instead of 25,
the last part of the input is no longer cut off, `close()` does not hang when frames are left
unread, `output_to_gif()` works without a name, gray input works, and mkv/webm inputs open. It
can also be used with `with`.

> **Default change in 1.0.0 (approved by the maintainer):** `FFmpegVideoWritter` now stores
> yuv420p, like `VideoWriter`, so its .mp4 files play in browsers, QuickTime and phones. Before,
> ffmpeg picked 4:4:4 colour for RGB frames ("High 4:4:4 Predictive"), which many players
> refuse. yuv420p needs even sizes, so a frame with an odd width or height gets one extra black
> column or row (319x239 is stored as 320x240). The encoder is still the one ffmpeg picks for the
> file extension (H.264 for .mp4, mpeg4 for .avi, VP9 for .webm), with the old
> `-qscale:v 0.01` quality option.

The demo that used to be `main.py` is now
[`examples/draw_rectangles.py`](../examples/draw_rectangles.py):

```bash
python examples/quick_start.py                 # makes bouncing_ball.mp4
python examples/draw_rectangles.py --show      # half size, random rectangles, preview window
```

<p align="center"><img src="images/draw_rectangles.gif" alt="The bouncing ball video at half size with a random rectangle drawn on every frame" width="320"></p>
