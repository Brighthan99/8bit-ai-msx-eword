# E-Word 0.1

A word processor for the MSX2, in Korean, Japanese and English.

Proportional glyphs live on the disk and are read a screenful at a time, drawn
onto the 512×212 bitmap screen. You edit the document's own source — headings,
emphasis and picture anchors are visible characters — and `^L` typesets it.

## Run it in a browser

`web/eword.img.gz` is a bootable Nextor hard disk — the program, the fonts and
the sample documents — for [WebMSX](https://webmsx.org).

1. Open **<https://webmsx.org/?PRESETS=HARDDISK>**. The parameter turns the hard
   disk drive on; without it there is nothing to mount into.
2. Drag `eword.img.gz` onto the window, or use the HD icon in the bottom bar.
3. **Reset the machine.**
4. It boots into the file list: `AUTOEXEC.BAT` runs the program.

| key | |
|---|---|
| `Enter` | open the document under the bar |
| `^I` | the picture list, in the file list |
| `^L` | typeset preview; again in the preview to print |
| `Shift`+`↑` `↓` | a screenful at a time while editing; the page, in the preview |
| `TAB` | English → 한글 → かな, while editing |
| `^S` | save |
| `ESC` | back to the file list |
| `^Q` | quit to DOS |

`SAMPLE.MWD` shows every mark the format has, one page at a time.

## Run it on a real MSX

`dist/` holds the files themselves — no disk image, no system files. Copy them
into one directory on any medium your machine can read:

| | |
|---|---|
| `EWORD.COM` | the program |
| `BODY16.MWF` `DISP32.MWF` | body and heading faces — **required** |
| `KANA16.MWF` `KANA32.MWF` | kana and kanji; without them Japanese does not draw |
| `WORDS.MWK` | the kana→kanji dictionary |
| `*.MWD` `*.SC5` | documents and pictures |

It needs an **MSX2 with 128 KB of VRAM** (the screen is SCREEN 7, page 1) and
**MSX-DOS 2 or Nextor** — under DOS 1 a save is limited to one write. The whole
set is 4.7 MB, which is more than a floppy holds: the heading face alone is
2.9 MB, because it carries all 11,172 hangul syllables at 32×32 with four grey
levels.

## What is on the disk image

A 32 MB Nextor volume, 4.9 MB of it used, gzipped to under a megabyte because
the rest is zeros. Everything in `dist/`, plus the two lines that make it boot
on its own and the DOS that boots it.

| | |
|---|---|
| `EWORD.COM` | 40,011 |
| `BODY16.MWF` | 729,648 — body face, 16×16, four grey levels |
| `DISP32.MWF` | 2,901,056 — heading face, 32×32 |
| `KANA16.MWF` | 216,608 — kana and kanji, body size |
| `KANA32.MWF` | 864,032 — kana and kanji, heading size |
| `WORDS.MWK` | 2,505 — the kana→kanji dictionary |
| `SAMPLE.MWD` | 1,636 |
| `ENGLISH.MWD` `KOREAN.MWD` `JAPANESE.MWD` | 919 / 1,018 / 920 |
| `AIMSX.SC5` `BVOLLEY.SC5` `GAME.SC5` `WOODS.SC5` | 30,375 each — pictures |
| `AUTOEXEC.BAT` | 7 — `EWORD` |
| `NEXTOR.SYS` `MSXDOS2.SYS` `COMMAND2.COM` | the DOS, 32,882 together |

The three DOS files are WebMSX's own copies, taken from a boot disk it built:
`NEXTOR.SYS` differs between builds of Nextor, and the browser's kernel boots
only its own. They are in the image and nowhere else here. `dist/` has no system
files at all — a real MSX boots its own.

## Documents

`.MWD` is UTF-8 text with a short header. One line is one paragraph; where a
line breaks is the renderer's decision, so the same file fits any screen width.

```
#!MWD1
title: The Road Not Taken
font: body16
printfont: disp32

# A heading
> A quote, indented, with a rule down its left edge
~ A caption, in grey
-> Right aligned          <-> Centred
**bold** and __underline__, escaped with \# \* \_
![caption](WOODS.SC5 crop=0,60,256,106 align=right float=top)
```

The space after `#`, `>`, `~`, `->` and `<->` is part of the mark: `#제목` with
no space is an ordinary line that begins with a hash, so a document that wants
to write one can.

## Licence

MIT ([LICENSE](LICENSE)). The font packs are rendered from Noto Sans KR/JP and
stay under the SIL Open Font License; the DOS inside the browser image belongs
to Nextor and the MSX Licensing Corporation. [NOTICE.md](NOTICE.md) says what is
what.

## Disclaimer

This program writes to disk. Keep a copy of any document you care about.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
