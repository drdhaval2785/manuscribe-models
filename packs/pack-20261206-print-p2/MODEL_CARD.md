# pack-20261206-print-p2

A recognition pack for Manuscribe: a line segmenter and a line recogniser for printed Devanagari books, and a Sanskrit
character language model, with the parameters of the stages between them (pipeline version 2). This is a printed-book
pack (`variant` "printed-book"), not a manuscript pack. There is no word spacer: the recogniser predicts word spaces
itself. Weights: segmenter, recogniser and language model CC BY-NC-SA 4.0. Made with devanagari-manuscript-ocr 0.14.2
(https://github.com/drdhaval2785/devanagari-manuscript-ocr).

It reads printed type at book-page scale. It is meant for printed books, not manuscripts: Manuscribe's default for
sa-Deva stays the manuscript pack (`pack-20261128b-p2-s1` or a later one), and this pack is fetched only when chosen.
Its segmenter and recogniser learned printed pages, not manuscript pages.

## Segmenter

Run `printseg1` (pass 26). [seg-train] printed-page segmenter, run 'printseg1' (2026-12-06 21:58); data data/printed_seg:
train 145 pages, val 18, test 18; 960 px high, 512 px crops; device mps.

Trained on printed pages of these books (pages and Surya line boxes):

- `ABCH_commentary`: 100 pages, 5,744 line boxes, 200 dpi.
- `Mahabhashya`: 82 pages, 2,909 line boxes (one blank page left out), 200 dpi.

In all 181 pages and 8,653 boxes: 145 training pages (80 ABCH commentary, 65 Mahabhashya), 18 validation pages (10 and
8), and 18 test pages (10 and 8). It was trained from random weights at 960 px with 512 px crops, with the same target
maps and augmentations as the manuscript and Latin segmenters; its lines are put in `xycut` order, so a two-column page
is read column by column.

Training images are 1,712–1,934 px high (p10–p90; median 1,920, the two books ranging 1,684–2,000); Manuscribe renders a
side at about the median. On the 18 held-out test pages: baseline F1 0.996, line precision 0.981, recall 0.986, F1
0.983. On the 18 validation pages: baseline F1 0.989, line F1 0.960.

## Recogniser

Characters: 100 (plus the CTC blank). Run `printed1`, best at pass 12: the same CRNN shape as the manuscript packs
(48 px high, stride 4, two BiLSTM layers), trained from random weights.

Training lines are Surya CTC pairs from the two printed books: 5,558 lines, 286,628 characters. Kept were lines whose
text is at least 60 bytes, with Devanagari letters, spaces and punctuation only and no word beginning with ग्र; runs of
whitespace became one space. Split by page about 80/10/10 per source:

- training: 4,418 lines (ABCH commentary 3,088; Mahabhashya 1,330)
- validation: 585 lines (417; 168)
- test: 555 lines (390; 165)

Word spaces are kept in the training text and in the alphabet (one space class), and the recogniser predicts them
itself; there is no word spacer.

Measured on lines never trained on (CER is the character error rate, GER the akṣara, or grapheme, error rate):

| lines | greedy CER | greedy GER | + LM CER | + LM GER |
|---|---|---|---|---|
| validation, 585 | 7.74 % | 10.66 % | 7.44 % | 9.62 % |
| test, 555 | 7.13 % | 9.90 % | 6.71 % | 8.76 % |

Some of the remaining error is in the supplied Surya labels rather than the reading: on several pages the model agrees
with the image where the label does not, so treat the scores as agreement with those labels, not with a proof-read
text.

## Language model

Lines are read with a character 6-gram language model: a prefix beam search over the recogniser's probabilities, each
reading weighed by how its letters run in Sanskrit (alpha 0.2, beta 0.75, beam 16; prune -7.0; a boundary after one
costs log(0.5)). Daṇḍas, digits, marks and spaces are one boundary symbol to it. Its parts, mixed by weight:

- `lexica` (weight 0.7): 16,059,845 letters of the lexica texts (115 works in IAST, 790,200 sentences); 2,072,531
  n-grams, those seen under 3 times left out; 10.3 MB.
- `own` (weight 0.3): 2,724,001 letters of the manuscripts' own transcriptions; 2,359,148 n-grams; 11.6 MB.

The alpha and beta were tuned on the printed validation lines. With the language model, validation and test score
7.44 % and 6.71 % CER, and 9.62 % and 8.76 % GER, against 7.74 % and 7.13 % CER and 10.66 % and 9.90 % GER letter by
letter.

## Licence

The segmenter, recogniser and language model are CC BY-NC-SA 4.0. The training data are the printed Devanagari line
pairs supplied for this pack (ABCH commentary and Mahabhashya Surya CTC sets) for the recogniser, and the printed pages
of those books with their Surya line boxes for the segmenter.

## Consent

No contributed data. The segmenter learned from the printed pages of the two books and their Surya line boxes; the
recogniser from their Surya CTC line pairs. No manuscript images and no lines contributed from Manuscribe were used for
these two models. The language model is the same 6-gram mixture as `pack-20261128b-p2-s1`, built from the lexica texts
and the manuscripts' own transcriptions; it contains no printed-book text.

Language and script: sa-Deva only. Lines and pages of another language or script are never mixed into these models'
training. This pack reads printed Devanagari books; for manuscript hands use `pack-20261128b-p2-s1` or a later
manuscript pack.
