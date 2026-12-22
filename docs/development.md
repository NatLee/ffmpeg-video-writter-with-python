[Back to the README](../README.md)

# Development

## How it works

```mermaid
flowchart LR
    loop["your loop<br/>numpy frames"] --> check{"check the frame<br/>shape · dtype<br/>size · channels"}
    check -- "bad frame" --> frameerr["FrameError<br/>nothing sent, video intact"]
    check -- "ok" --> pipe["stdin pipe<br/>raw bytes"]
    pipe --> ffmpeg["ffmpeg<br/>encode and mux"]
    ffmpeg --> file[("out.mp4")]
    ffmpeg -- "stderr" --> drain["background thread<br/>keeps the last 40 lines"]
    ffmpeg -. "quits, pipe breaks<br/>or exit code ≠ 0" .-> ffmpegerr["FFmpegError<br/>with ffmpeg's own message"]
    drain -.-> ffmpegerr
```

The first frame starts ffmpeg with the frame size, pixel format and frame rate on its command
line. Each later frame is checked against that, then written to ffmpeg's standard input as raw
bytes. ffmpeg's error log is read in the background all the time. When ffmpeg exits early, when
a write hits a broken pipe, or when `close()` sees a non-zero exit code, that log goes into the
exception.

## Run the tests

The tests need a real ffmpeg, so they run in Docker:

```bash
docker build -f tests/Dockerfile -t ffmpeg-video-writter-test .
docker run --rm ffmpeg-video-writter-test
```

Add `--build-arg PYTHON=3.8` to test with Python 3.8 and the ffmpeg 5.1 from Debian 12. CI runs
Python 3.8, 3.12 and 3.14 in Docker, plus Python 3.12 on Windows.
