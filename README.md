# Korotkoff LGPL

DTS and TrueHD in [Blood](https://blood-lang.org) alone, for use with [Korotkoff](https://github.com/sithtoast/korotkoff). They're apart from it because parts of them come from FFmpeg, and so are under the LGPL.

| | |
|---|---|
| `korotkoff_lgpl.dts` | DTS up to 5.1, and DTS-HD Master Audio up to 7.1 |
| `korotkoff_lgpl.truehd` | TrueHD and MLP, up to 7.1 |

They need Blood 0.0.22. To add them to a package of yours:

```sh
blood pkg add github:sithtoast/korotkoff-lgpl@v0.1.1 --name korotkoff_lgpl
```

```blood
let d = korotkoff_lgpl.dts.decoder(packets[0])?
for p in packets { let frames = d.feed(p, mut sound) }
```

They work packet by packet, just like [Korotkoff's](https://github.com/sithtoast/korotkoff#packets), with the same `feed`, `cut` and `bad`. `dts.is_dts` and `truehd.is_truehd` say whether a packet is a whole one to begin with.

## What it can't do

- The moving sounds of Atmos and DTS:X: it gives the 5.1 or 7.1 that's in there too.
- DTS-HD High Resolution and DTS 96/24 beyond their core, so they sound as plain DTS does. DTS Express isn't decoded at all.
- Anything but packets: bare `.dts` and `.thd` files need to be taken apart first.

## Licence

LGPL 2.1 or later: [LICENSE](LICENSE). [THIRD-PARTY.md](THIRD-PARTY.md) says what comes from FFmpeg. In short, a program that has this in it can be under any licence, but whoever gets the program has to be able to change this part and build it anew. The decoders come from [Bloodamp](https://github.com/sithtoast/bloodamp), by the same author.

DTS and Dolby are trademarks of their owners, who have nothing to do with this.
