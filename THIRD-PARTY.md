# Third-party material

These numbers are copied from libavcodec, a part of [FFmpeg](https://ffmpeg.org):

- in `src/dts_tables.blood`: `GUESSES`, `HIGHS`, `LOW_EXACT`, `JOINT`, and the step tables and filters where the standard's rounding differs, from `dcadata.c`
- in `src/dts_turn.blood`: the constant tables of the transforms, from `dcadct.c`
- in `src/dts_lossless.blood`: `LIFTS`, from `dcadata.c`
- in `src/truehd.blood`: `NOISE`, from `mlpdec.c`

They were rewritten as Blood in 2026, some of them rearranged. No code was copied, but `src/truehd.blood` is written after what FFmpeg's decoder in `mlpdec.c` does. Those three files come under this licence:

> Copyright (C) 2004 Gildas Bazin (`dcadata.c`)\
> Copyright (c) 2006 Benjamin Larsson (`dcadata.c`)\
> Copyright (C) 2016 foo86 (`dcadct.c`)\
> Copyright (c) 2007-2008 Ian Caulfield (`mlpdec.c`)
>
> FFmpeg is free software; you can redistribute it and/or
> modify it under the terms of the GNU Lesser General Public
> License as published by the Free Software Foundation; either
> version 2.1 of the License, or (at your option) any later version.
>
> FFmpeg is distributed in the hope that it will be useful,
> but WITHOUT ANY WARRANTY; without even the implied warranty of
> MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU
> Lesser General Public License for more details.

Everything else here is Copyright (C) 2026 William Holt, and under the same licence. Its text is in [LICENSE](LICENSE).
