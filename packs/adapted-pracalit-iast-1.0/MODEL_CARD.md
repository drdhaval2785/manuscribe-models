# adapted-pracalit-iast-1.0

A recognition pack for Manuscribe: the line segmenter, the line recogniser and the word spacer, with the
parameters of the stages between them (pipeline version 3, spacer version 1). Weights: recogniser CC BY 4.0
(Pracalit Kraken OCR (IAST output)); segmenter CC BY-NC-SA 4.0 (tseg2); language model CC BY-NC-SA 4.0
(20261128b); word spacer CC BY-SA 4.0 (full_e10_s1). Made with devanagari-manuscript-ocr 0.14.3
(https://github.com/drdhaval2785/lexicon_manuscripts/tree/main/manuscript_ocr).

This pack adapts the **Pracalit handwritten text recognition model for Kraken (IAST output)**, version 1.0,
by Alexander James O'Neill (Musashino University, ORCID 0000-0001-9982-2589), published on Zenodo under
CC BY 4.0:

> O'Neill, Alexander James (2026). *Pracalit Handwritten Text Recognition Model for Kraken (IAST output)*,
> version 1.0. Zenodo. https://doi.org/10.5281/zenodo.25736201

The model reads photographs of Nepalese manuscripts in Pracalit script and writes the text in IAST
romanisation. It was converted from Kraken's `.mlmodel` format to ONNX (opset 17) by `msocr.adapt`; ONNX
Runtime agrees with the PyTorch model to max |Δ| 0.00031. No language model is used by the Kraken model
itself, but this pack optionally reads lines with the Sanskrit 6-gram language model (build 20261128b).

## Source (Zenodo record 25736201)

- **Title:** Pracalit Handwritten Text Recognition Model for Kraken (IAST output)
- **Author:** Alexander James O'Neill, Musashino University (ORCID 0000-0001-9982-2589)
- **Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **DOI:** 10.5281/zenodo.25736201 (https://doi.org/10.5281/zenodo.25736201)
- **Model file:** https://zenodo.org/records/25736201/files/pracalit-iast-kraken-v1.0.zip
- **Reference dataset:** Zenodo 6967421 (10.5281/zenodo.6967421) — "OCR model for Pracalit for Sanskrit and
  Newar MSS 16th to 19th C., Ground Truth"
- **Reference article:** JOHD 10.5334/johd.90
- **Credit:** Alexander James O'Neill + the Dharmamitra project (dharmamitra.org)

The recogniser keeps its source licence (CC BY 4.0); the segmenter, language model and word spacer lent
from Manuscribe's own pack keep their own licences.

## Description (from the Zenodo README)

A handwritten text recognition model for Nepalese manuscripts in Pracalit script. It reads photographs of
manuscript leaves and writes the text in IAST romanisation. It runs with the free program Kraken on an
ordinary computer and needs no graphics card.

This is a new model, separate from "OCR model for Pracalit for Sanskrit and Newar MSS 16th to 19th C.,
Ground Truth" (10.5281/zenodo.6967421). That dataset, which is in Pracalit Unicode, was converted to IAST
and forms part of the training data here.

**Contents.** The model in two file formats (.mlmodel and .safetensors), a script that turns photos into
text, test results for each page, and a README with installation, use, data and method. The manuscript
images and transcriptions are not included.

**Data.** The model was trained on about 11,600 manuscript lines:

1. 1,321 hand-checked lines from nine manuscript sources, mainly the Guṇakāraṇḍavyūha (Cambridge University
   Library MS Add. 1322), the Saptaśatikā Prajñāpāramitā (Rare Sanskrit Buddhist Manuscript Preservation
   Project, RSBMP), an Aṣṭasāhasrikā Prajñāpāramitā (Asha Archives, ASK 5129) and the Ācāryakriyāsamuccaya
   (Kyoto University E/236, dated 1664).
2. 2,530 lines from the 2022 dataset: Vetālapañcaviṃśati, Madhyamasvayaṃbhūpurāṇa and Hitopadeśa, in Newar
   and Sanskrit.
3. 58 lines from manuscripts in Kyoto, Tokyo and Cambridge, checked in Dharmamitra's manuscript editor.
4. 3,898 partly checked lines from the rest of Aṣṭasāhasrikā ASK 5129.
5. 3,762 lines from a second Aṣṭasāhasrikā Prajñāpāramitā manuscript (RSBMP), read by the OCR of the
   Dharmamitra project and cleaned automatically, but not proofread.

**Method.** The network has four convolutional and three bidirectional LSTM layers (4.5 million parameters)
and was trained with Kraken 7.3. It was trained first on the hand-checked and 2022 data, then on all five
groups, and last on the checked lines with 1,000 lines of the second Aṣṭasāhasrikā. No language model is
used.

```
[1,64,0,1 Clr3,3,12 Gn4 Mp2,2 Clr3,3,24 Gn4 Mp2,2 Clr3,3,48 Gn4 Clr3,3,48 Gn4 Mp2,2 S1(1x0)1,3 Do0.5 Lbx256 Do0.5 Lbx256 Do0.5 Lbx256 Do0.5]
```

**Transcription.** The output follows the manuscript, not an edition. Scribal spellings such as satva and
sarvva are kept. Daṇḍas, half-daṇḍas and line-filling marks are written, and there are no spaces between
words.

**Accuracy.** On 22 hand-checked pages kept out of training (28,294 characters), the character error rate is
4.8% from the photograph with the included script, and 5.0% when line positions are supplied. Our earlier
Transkribus model scores 8.8% on the same pages. These pages come from manuscripts that are also in the
training data. For handwriting the model has not seen, expect 10 to 20%. Before it was trained on the second
Aṣṭasāhasrikā, it made 19.4% errors on 20 difficult lines from that manuscript. Output should always be
checked against the leaf.

**Credits.** Transcription and editing by Alexander James O'Neill. The Dharmamitra project (dharmamitra.org)
supplied OCR and the manuscript editor for some materials. For the help received with the earlier ground
truth, see its Zenodo record (10.5281/zenodo.6967421).

## Recogniser (this pack)

- **Characters:** 64 (plus CTC blank = 65 classes)
- **Input:** grey line image, height 64 px, any width, layout NC1T
- **Prepare:** height 64, pad 16, stride 8
- **Decode:** CTC greedy, blank 0, normalisation NFC
- **ONNX:** opset 17, input `x`, output `y`, max |Δ| vs PyTorch 0.00031 at widths 640/1001/1500

## Segmenter (lent from pack-20261228-sa-Shrd)

Run `tseg2`, trained on 4555 manuscript pages (developer's own manuscripts only; no contributed data).
Segmenter licence: CC BY-NC-SA 4.0.

## Language model (lent from pack-20261228-sa-Shrd)

Build 20261128b, character 6-grams over Devanagari letters, mixed from lexica (weight 0.7) and the
manuscripts' own transcriptions (weight 0.3). LM licence: CC BY-NC-SA 4.0 (may learn from CC BY-NC texts).

## Word spacer (lent from pack-20261228-sa-Shrd)

Run `full_e10_s1`, trained on Pramāṇa's open release: Sanskrit Wikisource (CC BY-SA), SARIT (CC BY-SA),
Ambuda (CC0). Spacer licence: CC BY-SA 4.0.

## Consent

No contributed data: none of these models learned from lines contributed from Manuscribe. The recogniser
learned from Alexander James O'Neill's own transcriptions and the Dharmamitra project's ground truth, as
described in the Zenodo record.

## Language and script

sa-Newa only (Sanskrit in the Pracalit / Newa script). Lines and pages of another language or script are
never mixed into this recogniser's training.

## Licence and citation

The adapted recogniser is under CC BY 4.0, the licence of its source on Zenodo. Please cite:

> O'Neill, Alexander James (2026). *Pracalit Handwritten Text Recognition Model for Kraken (IAST output)*,
> version 1.0. Zenodo. https://doi.org/10.5281/zenodo.25736201

The segmenter, language model and word spacer keep their own licences (CC BY-NC-SA 4.0, CC BY-NC-SA 4.0
and CC BY-SA 4.0 respectively).
