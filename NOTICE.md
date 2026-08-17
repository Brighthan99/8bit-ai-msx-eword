# Third-party notices

What came from where, and which files are governed by something other than the
project licence.

## Project licence

Everything in this repository is **MIT** ([LICENSE](LICENSE)) **except** the font
packs and the DOS inside the disk image, below.

## The font packs — SIL Open Font License 1.1

`dist/BODY16.MWF`, `dist/DISP32.MWF`, `dist/KANA16.MWF`, `dist/KANA32.MWF`, and
the copies of them inside `web/eword.img.gz`, are bitmaps rendered from **Noto
Sans KR** and **Noto Sans JP**. They are Modified Versions of that font software
and stay under its licence:

```
(c) 2014-2021 Adobe (http://www.adobe.com/), with Reserved Font Name 'Source'.
This Font Software is licensed under the SIL Open Font License, Version 1.1.
```

The full text is in [LICENSE-OFL.txt](LICENSE-OFL.txt). The packs carry no
Reserved Font Name: they are `BODY16`, `DISP32`, `KANA16`, `KANA32`.

## The DOS inside the disk image — Nextor / MSX-DOS

`web/eword.img.gz` contains `NEXTOR.SYS`, `MSXDOS2.SYS` and `COMMAND2.COM` so
that it boots on its own in a browser. They are the copies
[WebMSX](https://webmsx.org) builds its own boot disks from, and they are not
part of this project — `dist/`, which is what a real MSX gets, has no system
files at all.

```
MSX-DOS is (c) 2018 The MSX Licensing Corporation
Nextor is (c) 2018 Nestor Soriano Vilchez
```

Nextor is distributed under MIT-like terms granted by the MSX Licensing
Corporation, with one restriction worth repeating here: **selling copies of it,
in source or binary form, is not allowed without permission from the copyright
holders.** The notice above must travel with any copy. See
<https://github.com/Konamiman/Nextor> for the full terms.

## The sample documents

Public-domain literature, as plain text:

| file | text |
|---|---|
| `ENGLISH.MWD` | Robert Frost, *The Road Not Taken* (1916) |
| `KOREAN.MWD` | 김유정, 「동백꽃」 (1936) |
| `JAPANESE.MWD` | 夏目漱石, 「坊っちゃん」 (1906) |

`SAMPLE.MWD` is the project's own.

## The pictures

All SC5 images were generated with an AI image model and converted to 256×212
MSX screen dumps by this project's own tools. No third-party rights are claimed
in them; they go under the project licence with everything else.
