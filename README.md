# mkv_test

Remux H.264 video from Matroska into MP4 using [vdk](https://github.com/deepch/vdk) v0.0.36. This is a fixed-path example. [main.go](main.go) copies compressed packets without transcoding.

**Use a fresh directory for every run.** The program takes no path arguments. It opens the output with `O_TRUNC` before reading the tracks. An existing MP4 with the matching name will be erased even if the input is unreadable after opening.

## Local example

Use Go 1.26.0 or later, a POSIX shell, FFmpeg with libx264 and ffprobe. Run this from the checkout. The sample creates two seconds of synthetic video, so you need no camera or recording.

```sh
(
  set -e
  work=$(mktemp -d)
  echo "$work"
  go build -o "$work/remux" .
  cd "$work"
  stem=i10-2021-10-12-05-dev-nvr2-79fb2f36-1e26-4899-8106-e2319f7dc89c-0
  ffmpeg -v error -n -f lavfi -i testsrc2=size=320x240:rate=25 \
    -t 2 -an -c:v libx264 -bf 0 -g 25 "$stem.mkv"
  ./remux
  ffprobe -v error -show_entries stream=codec_name,width,height "$stem.mp4"
)
```

Look for `codec_name=h264`, `width=320` and `height=240`. The output stays in the printed directory. The loop can log `EOF` on normal completion. An early error may also return exit code zero, so check the MP4 itself.

## Development

Run `go test ./...` to check compilation. For a functional check, repeat the example in a fresh directory. If opening the input fails, compare its exact filename and working directory with [main.go](main.go).
