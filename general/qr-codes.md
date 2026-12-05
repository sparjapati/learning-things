# How a QR Code Works

> "The fundamental problem of communication is that of reproducing at one point either exactly or approximately a message selected at another point."
> — Claude Shannon, *A Mathematical Theory of Communication* (1948)
>
> *A QR code is that problem printed in ink — which is why a large share of it is error correction, not data.*

A QR (Quick Response) code is a black-and-white grid that encodes data as bits — black square = 1, white square = 0. A scanner photographs the grid, converts it to binary, then decodes that binary into text (a URL, a string, contact info, etc.).

Analogy: it's Morse code laid out in space instead of time — dots and dashes (**bits**) become black and white squares (**modules**) on a grid instead of beeps in a row.

![Example QR code encoding a URL](images/qr-code-example.png)

## Anatomy of the grid

- **Finder patterns** — the three identical nested-square bullseyes in three corners (top-left, top-right, bottom-left). They let a scanner instantly determine the code's position, size, and rotation regardless of the angle it's photographed from. Like the three legs of a tripod giving fixed reference points to triangulate position and tilt.
- **Alignment patterns** — smaller 5×5 bullseyes, present from version 2 upward, that correct for perspective distortion when the surface is curved or the photo is angled. Version 1 (21×21) has none; version 7 and up have several.
- **Timing patterns** — two alternating black/white lines, one along row 6 and one along column 6, running between the finder patterns. They mark where one module (grid cell) ends and the next begins, like tick marks on a ruler.
- **Format information** — 15 bits stored twice (around the top-left finder, and split between the other two): the error-correction level and the mask number, protected by a BCH code so a scanner can read them even when damaged. Without it the scanner would not know how to unmask or how many ECC codewords to expect.
- **Quiet zone** — a blank border (4 modules wide) around the code so the scanner can tell where it starts.
- **Data area** — the actual payload, encoded in binary according to a chosen mode (numeric, alphanumeric, byte/text, or Kanji), each packing bits at different efficiency. Bits are grouped into 8-bit **codewords** and laid into the free modules in a zigzag of two-column strips, starting at the bottom-right corner and moving upward.
- **Error correction bits** — redundant codewords computed with Reed-Solomon error correction (arithmetic over GF(256)), the same math used on CDs and DVDs to tolerate scratches. This is why a QR code still scans when dirty, torn, or partially covered by a logo — damaged codewords can be reconstructed from the redundant ones. Four levels (L/M/Q/H) trade data capacity for damage tolerance, restoring roughly 7%, 15%, 25% and 30% of the codewords. Reed-Solomon with *n* ECC codewords can fix up to *n/2* wrong codewords at unknown positions (or *n* if the positions are known, as with a logo you placed yourself). The percentages are of codewords, not of area: damage concentrated in a few codewords costs less than the same area spread across many.
- **Masking** — before printing, one of 8 XOR patterns is applied to the data and ECC modules so the code has no big blank or checkerboard-like areas that confuse a scanner. The encoder tries all 8, scores each on four penalty rules (long runs, 2×2 blocks, finder-like patterns, dark/light imbalance) and keeps the lowest; its number goes into the format information.

![QR code anatomy: finder, timing, and alignment patterns highlighted](images/qr-code-anatomy.png)

## Analogy for the whole thing

A QR code is a jigsaw-puzzle photo of a sentence (**the grid encoding the text**), printed with spare puzzle pieces baked in (**the Reed-Solomon codewords**). The three corner bullseyes are landmark pieces (**the finder patterns**) telling you which way is "up" and how big the picture is. The edge printed with a ruler (**the timing patterns**) tells you how wide each piece is, and a note on the box lid saying how many spares there are and how the picture was shuffled (**the format information**). Even if part of the puzzle is missing or smudged, the spare pieces let the scanner reconstruct the full sentence anyway (**error correction**).

## Which error-correction level?

Higher levels survive more damage but need more codewords, so the same text needs a bigger, denser code.

| Question to ask | L (~7%) | M (~15%) | Q (~25%) | H (~30%) |
|---|---|---|---|---|
| How likely is damage? | Almost none | Light wear | Heavy handling | Harsh or deliberate damage |
| Real-life example | A code on a screen shown at a slide-deck conference | A paper ticket in a pocket | A parcel label that gets scuffed in transit | A code on a factory part, or with a logo covering the centre |
| How much data must fit? | Maximum capacity or the smallest possible code | Typical default | Moderate | Short text only |
| Real-life example | A long vCard that must still scan from a small print | A URL on a poster | A short order id on a label | A 20-character part number |
| Can the reader rescan? | Yes, they retry from the screen | Usually | Rarely | Never, a damaged code is the only copy |
| Real-life example | Wi-Fi join code on a TV | A restaurant menu table card | An outdoor sticker on a lamp-post | A chip-etched or engraved serial |

Default to **M**; use **Q** or **H** when damage or a logo is expected, and **L** only for clean screens where size matters.
