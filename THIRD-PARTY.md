# Programs inside this app

The app starts these as separate programs. Their licences are in the `licenses`
folder next to them.

| Program | Licence | Source code |
| --- | --- | --- |
| yt-dlp 2026.12.12, official macOS release | Unlicense; the packaged program also contains parts under GPLv3+ and other licences, listed in its `THIRD_PARTY_LICENSES.txt` | https://github.com/yt-dlp/yt-dlp/tree/2026.12.12 |
| FFmpeg 9.0.1 | LGPL 2.1 or later | https://ffmpeg.org/releases/ffmpeg-9.0.1.tar.xz |
| dav1d 1.6.0, part of the FFmpeg build | BSD 2-Clause | https://downloads.videolan.org/pub/videolan/dav1d/1.6.0/dav1d-1.6.0.tar.xz |
| QuickJS-ng 0.19.0 | MIT | https://github.com/quickjs-ng/quickjs/tree/v0.19.0 |

FFmpeg is unmodified and built without its GPL parts, with these options:

    --pkg-config-flags=--static --disable-autodetect --disable-doc --disable-debug
    --disable-ffplay --disable-avdevice --enable-libdav1d --enable-videotoolbox
    --enable-audiotoolbox --enable-securetransport --enable-zlib

To use your own FFmpeg, replace `ffmpeg` and `ffprobe` in
`4K Amber.app/Contents/Resources/tools` and sign the app again with
`codesign --force --sign - "4K Amber.app"`.
