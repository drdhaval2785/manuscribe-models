# pack-20261228-sa-Shrd

A recognition pack for Manuscribe: the line segmenter, the line recogniser and the word spacer, with the parameters of the stages between them (pipeline version 2, spacer version 1). Weights: segmenter, recogniser, language model CC BY-NC-SA 4.0; spacer CC BY-SA 4.0. Made with devanagari-manuscript-ocr 0.14.3 (https://github.com/drdhaval2785/devanagari-manuscript-ocr).

## Segmenter

Run `tseg2`. [tseg] run tseg2: train 4555 pages, val 976, test 977; 0 pages left out because Kraken's segmentation of them is doubtful (data/tseg/flagged_pages.tsv); device mps

Trained on pages of these manuscripts (pages each, 4555 in all, as the training split stands at this pack's build; the run's log above gives the split it was trained on):

- AKGM_0025383: 175
- D1: 3
- LDII_10215: 62
- LDII_11636: 12
- LDII_15152: 21
- LDII_17963: 147
- LDII_1806: 3
- LDII_19634: 40
- LDII_19643: 43
- LDII_20405: 25
- LDII_22995: 20
- LDII_31161: 39
- LDII_37357: 34
- LDII_3746: 137
- LDII_4278: 95
- LDII_45364: 82
- LDII_46320: 161
- LDII_4639: 147
- LDII_5710: 57
- LDII_6225: 45
- LDII_6487: 52
- LDII_80136: 40
- LDII_82320: 92
- LDII_82336: 19
- LDII_82668: 95
- LDII_85885: 190
- LDII_9851: 74
- MB_00001: 34
- MB_00002: 12
- MB_00005: 25
- RTJ_1065: 6
- RTJ_1127: 152
- RTJ_1307: 11
- RTJ_1406: 52
- RTJ_1633: 111
- RTJ_1672: 1
- RTJ_4078: 37
- RTJ_4387: 174
- RTJ_4740: 78
- RTJ_4818: 80
- RTJ_4826: 73
- RTJ_4853: 100
- RTJ_4858: 7
- RTJ_4894: 47
- RTJ_4913: 12
- RTJ_4914: 418
- RTJ_4919: 6
- RTJ_4930: 144
- RTJ_4966: 48
- RTJ_4972: 150
- RTJ_5291: 88
- RTJ_5294: 62
- RTJ_5520: 267
- RTJ_5605: 142
- RTJ_5753: 22
- RTJ_6025: 208
- UPSS_1322: 72
- UPSS_2042: 6

Training images are 655–2345 px high (median 1033); Manuscribe renders a side at about the median.

## Recogniser

Characters: 99. Best pass 13 (validation mean CER 9.24 %). Trained, run after run:

- `sharada2` on 3 manuscripts at once, each given the same share of every pass: MB_00644, RTJ_3887, UPSS_72, cut from the U-Net's segmentation as Manuscribe cuts them
- `sharada3` on 5 manuscripts at once, each given the same share of every pass: AS_001, AS_002, MB_00644, RTJ_3887, UPSS_72, cut from the U-Net's segmentation as Manuscribe cuts them
- `sharada4` on 7 manuscripts at once, each given the same share of every pass: AS_001, AS_002, AS_003, AS_004, MB_00644, RTJ_3887, UPSS_72, cut from the U-Net's segmentation as Manuscribe cuts them
- `sharada7` on 8 manuscripts at once, each given the same share of every pass: AS_001, AS_002, AS_003, AS_004, AS_005, MB_00644, RTJ_3887, UPSS_72, cut from the U-Net's segmentation as Manuscribe cuts them
- `sharada8` on 9 manuscripts at once, each given the same share of every pass: AS_001, AS_002, AS_003, AS_004, AS_005, MB_00644, RTJ_3887, UPSS_72, MM_101, cut from the U-Net's segmentation as Manuscribe cuts them
- `sharada9` on 10 manuscripts at once, each given the same share of every pass: AS_001, AS_002, AS_003, AS_004, AS_005, AS_006, MB_00644, RTJ_3887, UPSS_72, MM_101, cut from the U-Net's segmentation as Manuscribe cuts them
- `sharada10` on 11 manuscripts at once, each given the same share of every pass: AS_001, AS_002, AS_003, AS_004, AS_005, AS_006, SK_201, MB_00644, RTJ_3887, UPSS_72, MM_101, cut from the U-Net's segmentation as Manuscribe cuts them
- `sharada11` on 12 manuscripts at once, each given exactly its training line count once per pass: AS_001, AS_002, AS_003, AS_004, AS_005, AS_006, SK_201, SK_202, MB_00644, RTJ_3887, UPSS_72, MM_101, cut from the U-Net's segmentation as Manuscribe cuts them
- `sharada12` on 13 manuscripts at once, each given exactly its training line count once per pass: AS_001, AS_002, AS_003, AS_004, AS_005, AS_006, AS_007, SK_201, SK_202, MB_00644, RTJ_3887, UPSS_72, MM_101, cut from the U-Net's segmentation as Manuscribe cuts them

The transcriptions of AS_001, AS_002, AS_003, AS_004, AS_005, AS_006 are the developer's own.

AS_007 (Raghuvamsham Sharada Manuscript, siglum M5) is a Sharada manuscript from the MIDF dataset (folio sides 1r–3r), added to the pool in sharada12 with 30 training pages, 10 validation pages and 10 test pages (50 lines).

The transcriptions of RTJ_3887 (bhuvaneśvarī pañcāṅgam rudrayāmale, e-text M00630), UPSS_72 (mātṛkātantra, e-text M00634) are Muktabodha Indological Research Institute's diplomatic e-texts (muktabodha.org, CC BY-NC 4.0), typed from eGangotri's scans of manuscripts of the Shri Raghunath Temple SSS Library, Jammu (RTJ) and the Uttar Pradesh Sanskrit Sansthan, Lucknow (UPSS); their lines were paired with the scans' rows by devanagari-manuscript-ocr's msocr/muktabodha.py. That is why this recogniser and the language model are under CC BY-NC-SA 4.0.

MM_101 (Prānahaṃsagati, siglum L) is a Sharada manuscript from the MIDF dataset, added to the pool in sharada8 with 5 training pages, 2 validation pages and 2 test pages (66 lines over 9 folio sides).

SK_201 is a Sharada manuscript from the MIDF dataset (folio sides 7–95), added to the pool in sharada10 with 48 training pages, 16 validation pages and 16 test pages (802 lines).

SK_202 is a Sharada manuscript from the MIDF dataset (folio sides 3–85), added to the pool in sharada11 with 49 training pages, 16 validation pages and 18 test pages (829 lines).

It reads the hands it learned from best; a hand it has never seen reads worse, the more so the further that hand is from these. Pooling over more hands is what makes it read new ones better.

## Word spacer

Run `full_e10_s1`, trained on Pramāṇa's open release: Sanskrit Wikisource (CC BY-SA), SARIT (CC BY-SA), Ambuda (CC0). Threshold 0.45.

## Language model

Lines are read with a character 6-gram language model: a prefix beam search over the recogniser's probabilities, each reading weighed by how its letters run in Sanskrit (alpha 0.4, beta 1.0, beam 16). Daṇḍas, digits and marks are one boundary symbol to it. Its parts, mixed by weight:

- `lexica` (weight 0.7): 16,059,845 letters of the lexica texts (115 works in IAST, 790,200 sentences); 2,072,531 n-grams, those seen under 3 times left out; 10.3 MB.
- `own` (weight 0.3): 2,724,001 letters of the manuscripts' own transcriptions (38,651 lines); 2,359,148 n-grams; 11.6 MB.

Measured on lines never trained on: 2026-11-26, the pooled recogniser pool2 on the last page of each of its ten manuscripts, a quarter fewer character errors (3.79 % to 2.85 %) and three tenths fewer akṣara errors (6.18 % to 4.28 %) than reading letter by letter; 2026-11-27, pool3b on held-out test pages, LDII_85885 2.77 % to 2.31 %, RTJ_4387 3.41 % to 2.58 %, RTJ_4914 4.81 % to 3.21 %, RTJ_1127 2.40 % to 1.78 % of characters wrong. Daṇḍas and digits are not its business.

## Consent

No contributed data: none of these models learned from lines contributed from Manuscribe.

Language and script: sa-Shrd only. Lines and pages of another language or script are never mixed into these models' training.
