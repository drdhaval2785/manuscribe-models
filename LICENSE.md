# Licences

The models' weights in `packs/` (the segmenter, the recogniser, the language model and the word spacer, and the
parameter files beside them) are licensed per model; each pack's `manifest.json` gives the licence of each, and its
`MODEL_CARD.md` says what each learned from.

- Packs made from 27 November 2026 on: the segmenter, the recogniser and the language model under the Creative Commons
  Attribution-NonCommercial-ShareAlike 4.0 International licence (CC BY-NC-SA 4.0,
  https://creativecommons.org/licenses/by-nc-sa/4.0/), because they may learn from manuscripts whose transcriptions
  are under CC BY-NC 4.0 (Muktabodha Indological Research Institute's diplomatic e-texts); the word spacer under the
  Creative Commons Attribution-ShareAlike 4.0 International licence (CC BY-SA 4.0,
  https://creativecommons.org/licenses/by-sa/4.0/), because it learns from Sanskrit Wikisource and SARIT (CC BY-SA)
  and Ambuda (CC0) through Pramāṇa's open release.
- Packs made before that date (pack-20261124-p1-s1, pack-20261124b-p1-s1, pack-20261126-p2-s1): every model under
  CC BY-SA 4.0, as they were published.
- Adapted packs (`adapted-…`): the outside model keeps the licence its makers published it under, which its manifest
  states with its source, its makers and where it was published (for example adapted-catmus-medieval-1.6.0: CATMuS
  Medieval 1.6.0, CC BY 4.0, https://doi.org/10.5281/zenodo.15030337, converted from kraken to ONNX); the segmenter
  and the parameters lent to it by Manuscribe's own pack keep theirs. adapted-ndl-kotenseki-lite-1.4.3: NDL古典籍OCR-Lite
  1.4.3 by the National Diet Library, Japan, CC BY 4.0, https://github.com/ndl-lab/ndlkotenocr-lite; its line detector
  and recogniser are not on this site but fetched by Manuscribe from NDL's repository, and only its manifest, its list
  of characters (from NDL's NDLmoji.yaml) and the pipeline's parameters are here. adapted-chat-0: CHAT v0's recogniser
  (Colin Brisson, Frédéric Constant, Marc Bui, Numerica Sinologica; CC BY-NC 4.0, https://github.com/colibrisson/CHAT_models),
  converted from kraken to ONNX, with NDL's line detector (CC BY 4.0, fetched from NDL); not for commercial use.
  adapted-greekhtr-s9-12: GreekHTR's recogniser for Greek minuscule of the 9th–12th century (Annette von Stockhausen,
  Berlin-Brandenburgische Akademie der Wissenschaften; CC BY-SA 4.0, https://doi.org/10.5281/zenodo.15838142),
  converted from kraken to ONNX, so that a work made from it is shared alike; its segmenter is the Latin pack's.
  adapted-ppocrv6-small-… (Arabic, Hebrew, Syriac, Church Slavonic, Georgian, Classical Armenian, Geʽez, Malayalam):
  PP-OCRv6 (small) for kraken by Benjamin Kiessling (ALMAnaCH, Inria Paris; Apache-2.0,
  https://doi.org/10.5281/zenodo.21788405), converted from kraken to ONNX and kept once, in `recogniser/adapted/ppocrv6-small/`,
  for every pack that reads with it; their segmenter is the Latin pack's, fetched from its folder.
  adapted-ppocrv6-ethiopic-medium: Teodor Bors's fine-tune of PP-OCRv6 (medium) for Geʽez manuscripts (Apache-2.0,
  https://doi.org/10.5281/zenodo.22757232). adapted-sinai-samaritan-v4: a kraken recogniser for Samaritan Pentateuch
  manuscripts (MIT, https://doi.org/10.5281/zenodo.13814200), its Hebrew letters written as Samaritan.
  adapted-rabus-crnn-glagolitic: Achim Rabus's CRNN-CTC for Croatian Glagolitic manuscripts (Apache-2.0,
  https://huggingface.co/achimrabus/crnn-ctc-glagolitic), converted to ONNX. adapted-pndaza-burmese-kraken: pndaza's
  Burmese Kraken OCR (CC BY 4.0, https://huggingface.co/pndaza/burmese-kraken-ocr), converted to ONNX.
  adapted-thaocr-crnn-v3: ThaOCR's line recogniser for Khmer (Apache-2.0, https://huggingface.co/Thareah/ThaOCR-models),
  not on this site but fetched by Manuscribe from ThaOCR's repository at a fixed version.
  adapted-paddle-ppocrv5-{ta,te,th,korean}: PaddleOCR's PP-OCRv5 recognisers for Tamil, Telugu, Thai and Korean
  (PaddlePaddle, Apache-2.0, https://huggingface.co/PaddlePaddle), not on this site but fetched by Manuscribe from
  PaddlePaddle's repositories at a fixed version. adapted-easyocr-kannada-g2: EasyOCR's Kannada recogniser (JaidedAI,
  Apache-2.0, https://github.com/JaidedAI/EasyOCR), converted to ONNX.

ONNX Runtime Web, in `runtime/`, is Microsoft's, under the MIT licence: see the LICENSE file beside it.
