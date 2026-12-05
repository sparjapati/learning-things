# How a ZIP File Works

> "Information is the resolution of uncertainty."
> — Claude Shannon
>
> *Compression works by removing everything that was never uncertain: repetition and predictability.*

A ZIP file bundles two separate ideas: a **compression algorithm** that shrinks each file's data, and a **container format** that packs multiple compressed files into one archive with a lookup table for finding them again.

## Compression — DEFLATE (LZ77 + Huffman coding)

- **LZ77 (duplicate elimination)** — scans the data for repeated sequences and replaces later occurrences with a short **(distance, length)** pointer, "go back *distance* bytes, copy *length* bytes", instead of repeating the text. DEFLATE looks back at most 32 KiB (the **window**) and matches are 3 to 258 bytes long; a match may even overlap itself, so "go back 1, copy 20" produces 20 copies of one byte. Analogy: instead of rewriting a paragraph you already wrote (**a repeated byte sequence**), you scribble "same as 3 lines up, copy 12 words" (**a (distance, length) pointer**) — much shorter than the original.
- **Huffman coding (frequency-based recoding)** — after duplicates are removed, the remaining literals and pointers are re-encoded so common ones get short binary codes and rare ones get longer codes. Analogy: Morse code gives "E" (**a frequent symbol**) a single dot, while "Q" (**a rare symbol**) gets four symbols — frequent things are cheap, rare things are expensive, and the average message gets shorter.

Together, LZ77 (finds repetition) and Huffman coding (exploits symbol frequency) make up DEFLATE, the algorithm ZIP normally uses to compress each file. ZIP also allows **stored** (method 0, no compression, used when compressing would not help, e.g. already-compressed JPEGs) and newer methods such as bzip2, LZMA and Zstandard. Data that is already compressed or random barely shrinks, because there is no repetition left to remove.

## Container format — packing many files into one archive

A ZIP archive isn't compressed as one giant blob. Each file is compressed independently and stored as its own entry, followed by a table of contents at the end:

![ZIP file container structure: per-file headers and data, followed by a central directory](images/zip-file-structure.png)

- Each **local file header** (signature `PK\x03\x04`) carries that entry's filename, compression method, compressed/uncompressed size, and a **CRC-32 checksum** — a fingerprint used to verify the data wasn't corrupted after decompression. (When an archive is written as a stream, the sizes and CRC may instead follow the data in a *data descriptor*, and the central directory is then the only reliable source for them.)
- The **central directory** (a sequence of entries with signature `PK\x01\x02`), appended at the very end, lists every entry along with its byte offset in the file. It is followed by a fixed **end-of-central-directory record** (EOCD, `PK\x05\x06`) holding the entry count and the central directory's size and offset. A ZIP reader starts at the *end* of the file: it finds the EOCD (searching backwards, since a trailing comment of up to 65,535 bytes may follow it), reads the table of contents, then seeks directly to just the file it wants — without decompressing everything else first. That's why extracting a single file from a large ZIP is nearly instant instead of requiring a full pass through the archive.
- Because the directory is at the end, **appending** a file only overwrites the old central directory with the new entry's local header and data, then writes a fresh directory after it; nothing before it moves. **Deleting** an entry just drops it from the directory (the bytes stay as dead space until the archive is rewritten). Readers trust the central directory, not the local headers, so a file hidden in the gap is invisible to them.
- The CRC-32 detects accidental corruption only; it is not a security check, and ZIP's classic password encryption is weak (use AES-based zip or a different container if secrecy matters).

## Real-life analogy

A ZIP file is like a moving box where each item of clothing is vacuum-sealed separately (**independent per-file compression**), with a packing list taped inside the lid (**the central directory**) telling you exactly which sealed bag holds the blue shirt (**the entry's local header and data**) and where to find it (**its byte offset**) — so you don't have to unpack the whole box just to grab one item. The lid is the end of the file, which is why you open it from that side (**the reader starts from the EOCD record**), and the label on each bag with its weight and a tamper check (**the CRC-32**) tells you if the bag was damaged.

Packing everything into one big sealed block instead (as `.tar.gz` does) compresses slightly better across files, but then finding one shirt means opening the whole block (**no random access**).

## ZIP or `.tar.gz`?

Both bundle many files and compress them; they differ in *where* compression happens, which decides what is cheap.

| Question to ask | ZIP (per-file compression) | `.tar.gz` (compress the whole stream) |
|---|---|---|
| Do you need one file out of a large archive? | Yes: read the central directory, seek straight to it | No: the gzip stream must be decompressed from the start to reach it |
| Real-life example | A user downloads a 2 GB asset bundle and opens one image from it | A nightly backup that is only ever restored whole |
| Are there many small, similar files? | Compresses each on its own, so shared text is repeated in every entry | Repeats across files compress together, so it is usually smaller |
| Real-life example | A folder of unrelated photos and PDFs | Ten thousand similar JSON config files or source files |
| Must it keep Unix permissions, owners and symlinks? | Only through optional extra fields with uneven tool support | Natively, which is why Linux packages and containers use it |
| Real-life example | A Windows user emailing a document set | A Linux source release tarball |
| Do you add files later? | Cheap: new data and a fresh directory go at the end | Awkward: appending to a compressed stream means rewriting it |
| Real-life example | An office app adding an attachment to its document file (`.docx` is a ZIP) | A tarball written once by a build job |

Default to ZIP when people open single files or use Windows and macOS tools; to `.tar.gz` for whole-archive Unix distribution.

