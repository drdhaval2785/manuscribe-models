# Manuscribe's recognition models

The files Manuscribe fetches to read manuscript pages in the browser: a line segmenter, a line recogniser for
Devanagari manuscripts and a word spacer for Sanskrit, in ONNX, with the parameters of the steps between them, and
ONNX Runtime Web to run them. Manuscribe (Settings › Recognition) reads `index.json`, fetches the newest pack it can
read and the runtime the browser needs, checks every file's SHA-256 against the manifest, and keeps them in the
browser; recognition then runs on the device, offline, and nothing is sent anywhere.

## Repository layout

- `index.json`: the packs and runtimes on this site.
- `packs/<pack>/`: a pack's `manifest.json` (every file's checksum, the inputs and outputs of each network, what
  each model learned from) and `MODEL_CARD.md`. Packs no longer bundle model files themselves: each manifest uses
  `fetch` to point at the shared component folders below, so changing only the segmenter or only the recogniser does
  not require duplicating the other parts.
- `segmenter/`: shared segmenter models, one folder per run (`tseg1`, `tseg2`, `printseg1`, `tseg-latn1`…).
- `recogniser/`: shared recogniser models, organised by script (`devanagari/`, `sharada/`) and then by run
  (`ft4`, `pool2`, `sharada3`, `sharada8`…). Each run folder holds `recogniser.onnx` and `recogniser_chars.json`.
  `recogniser/adapted/` holds recognisers from adapted (third-party) packs.
- `language_model/`: shared language-model components. `language_model/sanskrit/<run>/` holds `lexica.bin.gz` and
  `own.bin.gz` for each LM build.
- `spacer/`: shared word-spacer models. `spacer/full_e10_s1/` holds `spacer.onnx` and `spacer.json`.
- `pipeline/`: shared pipeline parameters, one folder per version (`v1`, `v2`, `v2-print`, `v6`, `v6-xberg`).
- `runtime/onnxruntime-web-<version>/`: ONNX Runtime Web's files as published on npm, unchanged (MIT licence).
- `contribute.json`: where Manuscribe sends corrected lines that their editors agree to contribute for training (an
  issue in the inbox repository it names), and the public key it seals them to, so that only the maintainer can open
  them.

## How packs reference shared files

Each pack's `manifest.json` names its models and files with a `fetch` field giving the path to the shared copy,
relative to the pack's folder. For example, `packs/pack-20261126-p2-s1/manifest.json` has:

```json
"segmenter": { "fetch": "../../segmenter/tseg1/segmenter.onnx", … }
"recogniser": { "fetch": "../../recogniser/devanagari/pool2/recogniser.onnx", … }
"spacer": { "fetch": "../../spacer/full_e10_s1/spacer.onnx", … }
```

and its `files` section:

```json
"pipeline.json": { "fetch": "../../pipeline/v2/pipeline.json", … }
```

Manuscribe fetches each file from its `fetch` address (or from the pack's folder where there is no `fetch`), checks
its SHA-256 against the manifest, and keeps it in the browser. A file already kept with the same checksum from
another pack is not fetched again: a new pack whose segmenter, spacer and runtime are those of the last fetches only
fetches what changed.

Older published packs remain in `packs/<pack>/` exactly as they were: their `index.json` entries, manifests and
files continue to work unchanged. New packs are built against the shared folders.

## Model cards

Each pack keeps its `MODEL_CARD.md` describing what the models learned from. Licences are as stated in each pack's
manifest and `MODEL_CARD.md` (from 27 November 2026 the segmenter, the recogniser and the language model
CC BY-NC-SA 4.0, the word spacer CC BY-SA 4.0; earlier packs CC BY-SA 4.0 throughout; an adapted model its
source's licence). ONNX Runtime Web under MIT (`runtime/*/LICENSE`).

The packs are made by [devanagari-manuscript-ocr](https://github.com/drdhaval2785/devanagari-manuscript-ocr)
(`python -m msocr.export_onnx`, then `python -m msocr.site`); its reference pipeline in Python and Manuscribe's
JavaScript are held to give the same output by stage fixtures. Made with devanagari-manuscript-ocr 0.14.3, for
Manuscribe 0.14.3.

Packs for other scripts are outside models adapted for Manuscribe (`origin` "adapted" in the index; `python -m
msocr.adapt`): a model someone else made and published, converted to ONNX where it was not, and read as its makers
prepared their lines (the recogniser's `prepare` and `decode` in the manifest; a segmenter of another `kind`, such as
NDL's line detector, with its own `prepare`). Each keeps its source's licence, and its manifest names the source, its
makers and where it was published. A model already published in a form the browser runs is not copied here: its
manifest's `fetch` gives the address Manuscribe fetches it from (the makers' own, at a fixed version), and its
checksum, which Manuscribe checks as for any file of a pack. `index.json` gives each pack's language and script, and
`latest_by_script` the newest of each.