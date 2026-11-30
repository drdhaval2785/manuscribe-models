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

Licences: the models' weights as LICENSE.md and each pack's manifest say (from 27 November 2026 the segmenter, the
recogniser and the language model CC BY-NC-SA 4.0, the word spacer CC BY-SA 4.0; earlier packs CC BY-SA 4.0 throughout;
an adapted model its source's licence); ONNX Runtime Web under MIT (runtime/*/LICENSE).
