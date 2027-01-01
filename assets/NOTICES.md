# Artwork and source files

The [asset manifest](manifest.csv) pairs each PNG with its editable SVG. All paths in that file start at the repository root. Each composition uses outlined lettering and self-contained vector groups. No font installation or web request is needed to view an SVG.

## clankutils

The mechanic, wordmark, cast, colors and card lettering come from the [workshop identity](https://github.com/clankutils/clankutils/blob/main/docs/brand.md). The original [square mark](source/originals/clankutils/mark.svg), [cover](source/originals/clankutils/banner.svg), [wide banner](source/originals/clankutils/readme.svg) and [ten cards](source/originals/clankutils/cards/) accompany the exports. Keep the [MIT notice](licenses/MIT-clankutils-ticker.txt) with these materials.

The avatar is a direct export of the mark. The wide banners separate the two theme states. Compact variants keep the full mechanic and wordmark together. The cast strips reuse the original figures and fields. The landscape tool cards keep the original title outlines, description, ground and character. The wordmark, tool name and description share a left edge and sit vertically centered beside the figure. Leave catalog numbers and availability off these cards. The root cover retains the help command. The core card uses the same mechanic and Workshop Gold.

## Switchboard

The [Signal guide](https://github.com/clankutils/switchboard/blob/main/docs/brand.md) governs the Switchboard name and artwork. The unmodified [display](source/originals/switchboard/patch-cord-display.svg) and [exchange](source/originals/switchboard/exchange.svg) masters are included. The [cover composition](source/social/switchboard.svg) places them on Brass with an outlined description. This layout was adapted on 2026-12-31. Keep the complete source and [GNU AGPL version 3 only](licenses/AGPL-3.0-only-switchboard.txt) with the Switchboard material. No additional rights to the name or mark are granted.

## Ticker

The [Case Notes guide](https://github.com/clankutils/ticker/blob/main/assets/brand/README.md) covers the Ticker signature, records and paperclip. The [original social card](source/originals/ticker/social.svg) sits at its native dimensions on an extended Rose field. The original project license matches the [MIT notice](licenses/MIT-clankutils-ticker.txt) byte for byte.

## Lettering and export

Lilita One supplies the workshop titles. DM Sans sets descriptions. DM Mono Medium sets commands as well as catalog numbers and status labels in the original masters. The Case Notes line uses Zilla Slab Bold. Only paths are embedded. No font binaries are distributed. The font notices cover [Lilita One](licenses/OFL-lilita-one.txt), [DM Sans](licenses/OFL-dm-sans.txt), [DM Mono](licenses/OFL-dm-mono.txt) and [Zilla Slab](licenses/OFL-zilla-slab.txt).

To revise a composition, edit its SVG, update its accessible text and keep the original masters intact. Export the whole page in Inkscape at the width in the manifest. For example, this command produces a proof from the repository root.

```sh
inkscape assets/source/social/board.svg --export-width=1280 --export-filename=board-proof.png
```

Preserve the aspect ratio, check both centered crops and refresh the manifest if any exports change.
