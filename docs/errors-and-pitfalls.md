[Back to the README](../README.md)

# Errors and pitfalls

It started out of frustration: OpenCV's `VideoWriter` kept saving a 6 KB file with no frames in it, because one frame had a different size and nothing said so. Doing it with ffmpeg directly was not much better: ffmpeg just quit without a word.

## What the errors look like

[`examples/show_errors.py`](../examples/show_errors.py) makes the classic mistakes on purpose. This
is its real output (shortened):

```text
--- A frame with a different size halfway through
FrameError: frame 1 is 640x480 but this video is 640x360 (set by the first frame). Every frame
must have the same size; resize or crop it to 640x360 first.

--- Float frames scaled 0..1 (astype(uint8) would make them black)
FrameError: frame 0 has dtype float64 and looks scaled to 0..1 (min 0.5, max 0.5); uint8 would
make it black. Convert it with (frame * 255).round().astype(np.uint8).

--- An RGBA frame for an RGB video
FrameError: frame 0 has 4 channel(s) but pixel_format='rgb24' expects 3. For 4-channel frames
use pixel_format='rgba'.

--- A typo in the codec name
FFmpegError: ffmpeg stopped reading at frame 1 (exit code 8, writing /tmp/tmpd2lfecag/demo.mp4).
ffmpeg said:
  [vost#0:0 @ 0x559f2ac14140] Unknown encoder 'libx246'
  [vost#0:0 @ 0x559f2ac14140] Error selecting an encoder
  Error opening output file /tmp/tmpd2lfecag/demo.mp4.
  Error opening output files: Encoder not found
command: /usr/bin/ffmpeg -hide_banner -loglevel error -nostats -y -f rawvideo -pix_fmt rgb24
  -s 640x360 -framerate 30 -i pipe:0 -c:v libx246 -pix_fmt yuv420p /tmp/tmpd2lfecag/demo.mp4

--- ffmpeg is not installed
FFmpegNotFoundError: Cannot find 'ffmpeg-not-installed'. Install ffmpeg (it includes ffprobe)
and make sure it is on your PATH, or pass the full path with ffmpeg='/path/to/ffmpeg'. ...
```

A `FrameError` is raised before anything is sent, so the video written so far stays intact and
you can keep writing. An `FFmpegError` carries `.returncode`, `.stderr` and `.cmd` if you want to
log them.

## ffmpeg pitfalls this handles

**Why ffmpeg "quits silently".** When you pipe frames in, ffmpeg's error message goes to its
stderr. In a notebook, a GUI app or a background job nobody sees it. Python only notices on the
next write, as a bare `BrokenPipeError` (on Windows, `OSError: [Errno 22] Invalid argument`), or
never, if nobody checks the exit code. Here the log is kept and the exit code is always checked.

**Pipe buffering and hangs.** A pipe holds only about 64 KiB. If you capture ffmpeg's stderr but
don't read it, ffmpeg fills it and stops forever. If you stop reading a decoding ffmpeg's output
and then wait for it, both sides wait forever. The writer reads stderr on a background thread;
`VideoReader.close()` stops ffmpeg instead of waiting for it, so you can stop reading at any frame.

**Raw frames have no size.** `rawvideo` is just bytes. ffmpeg cuts them into frames using the
width and height you gave it at the start. One frame of a different size shifts everything
after it: a garbled video, and no error. Every frame is compared with the first one (or `size=`).

**Data types.** `frame.astype(np.uint8)` never complains: floats in 0..1 become 0 (a black
video), and 300 wraps around to 44. Frames that are not uint8 are accepted only when no value
would change; otherwise you get a `FrameError` that says how to convert.

**Colour order.** OpenCV gives you BGR, almost everything else RGB, and ffmpeg can't tell the
difference: red and blue swap. Use `pixel_format="bgr24"` for OpenCV frames.

**Pixel formats.** Given RGB input, ffmpeg picks 4:4:4 colour for H.264 ("High 4:4:4
Predictive"), which browsers, QuickTime and many phones refuse to play. The writer stores
`yuv420p` by default, the format every player supports.

**Odd sizes.** yuv420p keeps colour at half resolution in both directions, so the width and
height must be even. libx264 stops with `width not divisible by 2`. The writer pads odd sizes by
one black pixel.

**Frame rate of raw input.** Raw frames carry no timing, so ffmpeg assumes 25 fps unless told
otherwise. The writer always passes `fps`. (The 2020 version of this project had exactly this
bug: frames sampled at 27 fps played back at 25.)

**The overwrite question.** Without `-y`, ffmpeg asks "Overwrite? [y/N]" on its standard input,
which is your frame pipe. The writer always overwrites, like OpenCV's `VideoWriter`.

**Rotated phone videos.** ffmpeg turns frames upright while decoding, so a portrait video
decodes as 1080x1920 although its stream says 1920x1080. `VideoReader` and `probe()` read the
rotation and report the size you actually get.
