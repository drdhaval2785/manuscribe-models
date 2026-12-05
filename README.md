# Manuscribe's recognition models

The files Manuscribe fetches to read manuscript pages in the browser: a line segmenter, a line recogniser for
Devanagari manuscripts and a word spacer for Sanskrit, in ONNX, with the parameters of the steps between them, and
ONNX Runtime Web to run them. Manuscribe (Settings › Recognition) reads `index.json`, fetches the newest pack it can
read and the runtime the browser needs, checks every file's SHA-256 against the manifest, and keeps them in the
browser; recognition then runs on the device, offline, and nothing is sent anywhere.

- `index.json`: the packs and runtimes on this site.
- `packs/<pack>/`: a pack, its `manifest.json` (every file's checksum, the inputs and outputs of each network, what
  each model learned from) and `MODEL_CARD.md`.
- `runtime/onnxruntime-web-<version>/`: ONNX Runtime Web's files as published on npm, unchanged (MIT licence).
- `contribute.json`: where Manuscribe sends corrected lines that their editors agree to contribute for training (an
  issue in the inbox repository it names), and the public key it seals them to, so that only the maintainer can open
  them.

The packs are made by [devanagari-manuscript-ocr](https://github.com/drdhaval2785/devanagari-manuscript-ocr) (`python -m msocr.export_onnx`, then
`python -m msocr.site`); its reference pipeline in Python and Manuscribe's JavaScript are held to give the same output
by stage fixtures. Made with devanagari-manuscript-ocr 0.14.2, for Manuscribe 0.14.2.

Packs for other scripts are outside models adapted for Manuscribe (`origin` "adapted" in the index; `python -m
msocr.adapt`): a model someone else made and published, converted to ONNX where it was not, and read as its makers
prepared their lines (the recogniser's `prepare` and `decode` in the manifest; a segmenter of another `kind`, such as
NDL's line detector, with its own `prepare`). Each keeps its source's licence, and its manifest names the source, its
makers and where it was published. A model already published in a form the browser runs is not copied here: its
manifest's `fetch` gives the address Manuscribe fetches it from (the makers' own, at a fixed version), and its checksum,
which Manuscribe checks as for any file of a pack. `index.json` gives each pack's language and script, and
`latest_by_script` the newest of each.

## Reading a PDF with a pack

`manuscript_ocr`'s reference pipeline can apply any pack here to a PDF (or a page image) and write its reading:

```
cd ../manuscript_ocr
.venv/bin/python -m msocr.pdfpack --pack ../manuscribe-models/packs/pack-20261128b-p2-s1 book.pdf
```

The pack may be a folder or a name under `packs/` (`--list-packs` lists them). The command reads the pack's
`manifest.json`: it resolves each `file` and `fetch` (a relative path into a sibling pack, or a URL downloaded to
`~/.cache/manuscribe-models` and checked against its `sha256`), opens the segmenter and recogniser with ONNX Runtime,
loads the characters, the language model and the word spacer where the pack has them, and takes the segmenter height
from the pack's `pipeline.json`. Each PDF page is rendered with pypdfium2, the photographed leaf is found and drawn at
the pack's `page_height`, and the page is turned to the orientation that reads best (the pages of one PDF may differ).
The rows then come from `msocr.reference.run_page`, the same pipeline Manuscribe's JavaScript port copies.

The reading is written to a folder named after the PDF (`book/` for `book.pdf`, beside it): `page-0001.txt`,
`page-0002.txt`, … for the pages, and `book.txt` with all of them and `===== page N =====` markers. Each page file and
the combined text are written as that page is read, so a long run leaves usable output even if it is interrupted. The
whole-book XML and JSON are written when every selected page has been read. `--out-dir DIR` puts them elsewhere, and
`--stdout` also prints the combined text.

| switch | meaning |
|---|---|
| `--pages 3-10,14` | pages to read (1-based; default all) |
| `--layout tripatha` / `panchapatha` | block layout of a commentary manuscript (default linear) |
| `--xml` | also write `<stem>.xml`, a Manuscribe-style TEI (`<pb>` per page, `<lb>` per line, commentary `<cb>` blocks) |
| `--json` | also write `<stem>.json` with pages, blocks, lines, baselines and confidences |
| `--out-dir DIR` | write the page, text, XML and JSON files here |
| `--stdout` | also print the combined text |
| `--rotate 0`, `90`, `180`, `270` | skip auto-orientation and use a known quarter turn counter-clockwise |
| `--dpi 300` | PDF rasterisation (default 200; the pack's page height is what is read) |
| `--no-lm`, `--no-spaces` | read with the recogniser alone, or without the pack's word spacer |
| `--enhance stretch`, `otsu`, `sauvola`, `auto` | contrast help for a faded or tinted photograph |

It needs `pypdfium2` (or PyMuPDF with `--renderer mupdf`), `onnxruntime`, `numpy` and Pillow; the word spacer also
needs the `sanskrit_spacer` folder beside `manuscript_ocr`. A pack reads the hands it was trained on: the clean pages
of those hands read well, while a faded photograph of another hand may read poorly even though the segmenter finds its
lines.

Licences: the models' weights as LICENSE.md and each pack's manifest say (from 27 November 2026 the segmenter, the
recogniser and the language model CC BY-NC-SA 4.0, the word spacer CC BY-SA 4.0; earlier packs CC BY-SA 4.0 throughout;
an adapted model its source's licence); ONNX Runtime Web under MIT (runtime/*/LICENSE).
