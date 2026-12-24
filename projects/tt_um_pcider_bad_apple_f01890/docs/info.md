## How it works

The same netlist as `tt_um_pcider_bad_apple_vga` on TTGF26G: the Bad Apple!! melody and synchronized VGA video, stored in standard cells. In this copy the placement, fillers and Metal4 draw frame 1890 (at 30 fps) of the video.

Layout by cider, from the `frame-farm` branch of https://github.com/pcider/tt-bad-apple-art (release `farm-batch-005`, archive `f1887-1899.partial`). Only the top cell was renamed.

## How to test

Set the clock to 25.175 MHz and reset. `ui[0]` pauses the song and the video.

## External hardware

Tiny VGA PMOD on `uo`, audio on `uio[7:6]`.
