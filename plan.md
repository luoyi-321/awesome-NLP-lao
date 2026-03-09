# Awesome NLP Lao 🇱🇦

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for Natural Language Processing (NLP) in the Lao language (ພາສາລາວ).

Lao is a low-resource language with no explicit word delimiters (similar to Thai, Chinese, and Japanese), making NLP tasks particularly challenging. This list aims to be the most comprehensive collection of tools, datasets, models, and research for Lao NLP.

---

## Table of Contents

- [Libraries & Toolkits](#libraries--toolkits)
- [Pre-trained Language Models](#pre-trained-language-models)
- [Datasets & Corpora](#datasets--corpora)
- [Word Segmentation & Tokenization](#word-segmentation--tokenization)
- [Machine Translation](#machine-translation)
- [Speech (ASR & TTS)](#speech-asr--tts)
- [OCR (Optical Character Recognition)](#ocr-optical-character-recognition)
- [Named Entity Recognition (NER)](#named-entity-recognition-ner)
- [Sentiment Analysis](#sentiment-analysis)
- [Benchmarks](#benchmarks)
- [Unicode, Fonts & Input Methods](#unicode-fonts--input-methods)
- [Research Papers](#research-papers)
- [Conferences & Workshops](#conferences--workshops)
- [Organizations & Groups](#organizations--groups)
- [Contributing](#contributing)

---

## Libraries & Toolkits

### Python
| Name | Description | Link |
|------|-------------|------|
| **LaoNLP** | Comprehensive Lao NLP toolkit — word/syllable/sentence tokenization, POS tagging, Lao↔Thai transliteration, word dictionary, word vectors, grapheme clustering | [GitHub](https://github.com/wannaphong/laonlp) · [PyPI](https://pypi.org/project/laonlp/) |
| **Chamkho** | Word segmentation/breaking for Khmer, Lao, Myanmar, and Thai | [GitHub](https://github.com/veer66/chamkho) |
| **laonlp-enhanced** | Dictionary-based tokenizer for Lao using maximal matching, compatible with LaoNLP POS tagging | [Hugging Face](https://huggingface.co/laoNLP/laonlp-enhanced) |
| **Whisper** | OpenAI's general-purpose speech recognition model with Lao support | [GitHub](https://github.com/openai/whisper) |

### Java
| Name | Description | Link |
|------|-------------|------|
| **SEANLP** | Southeast Asia Natural Language Processing — Lao word segmentation | [GitHub](https://github.com/zhaoshiyu/SEANLP) |

### C/C++
| Name | Description | Link |
|------|-------------|------|
| **ICU** | International Components for Unicode — text processing support for Lao | [Website](https://icu.unicode.org/) |

### Perl
| Name | Description | Link |
|------|-------------|------|
| **Lingua::LO::NLP** | Various Lao text processing functions | [GitHub](https://github.com/mbethke/Lingua-LO-NLP) |

### Commercial / API
| Name | Description | Link |
|------|-------------|------|
| **Lingvanex** | NLP API — tokenization, POS tagging, NER, sentiment analysis for Lao | [Website](https://lingvanex.com/) |
| **Sketch Engine** | Corpus analysis — word sketches, thesaurus, concordances for Lao | [Website](https://www.sketchengine.eu/) |
| **Google Cloud Vision API** | OCR with Lao text recognition (TEXT_DETECTION & DOCUMENT_TEXT_DETECTION) | [Website](https://cloud.google.com/vision/) |

---

## Pre-trained Language Models

| Model | Architecture | Details | Link |
|-------|-------------|---------|------|
| **LaoPLM** (BERT-Small) | BERT | First transformer-based PLM for Lao (~12M params) | [Hugging Face](https://huggingface.co/GKLMIP/) · [Paper](https://arxiv.org/abs/2110.05896) |
| **LaoPLM** (BERT-Base) | BERT | Base-size BERT for Lao | [Hugging Face](https://huggingface.co/GKLMIP/) |
| **LaoPLM** (ELECTRA-Small) | ELECTRA | Efficient pre-training for Lao | [Hugging Face](https://huggingface.co/GKLMIP/) |
| **LaoPLM** (ELECTRA-Base) | ELECTRA | Base-size ELECTRA for Lao | [Hugging Face](https://huggingface.co/GKLMIP/) |
| **Lao RoBERTa Base** | RoBERTa | 124M params, trained on OSCAR-2109 | [Hugging Face](https://huggingface.co/) |
| **XLM-RoBERTa** | RoBERTa | Multilingual model with Lao support (100+ langs) | [Hugging Face](https://huggingface.co/xlm-roberta-base) |
| **mT5** | T5 (Encoder-Decoder) | Multilingual T5 covering 101 languages including Lao | [Hugging Face](https://huggingface.co/google/mt5-base) |
| **GKLMIP Pretrained Models** | BERT/ELECTRA | Various Lao tokenizer with SentencePiece | [GitHub](https://github.com/GKLMIP/Pretrained-Models-For-Laos) |

### Large Language Models (LLMs) with Lao Support
| Model | Notes | Link |
|-------|-------|------|
| **Lao LLM** (NUOL + SX Group) | First large-scale Lao AI system, joint project of National University of Laos and SX Group (2025) | [News](https://www.tourismlaos.org/) |
| **Google Gemma** | Supports 140+ languages including Lao | [Website](https://ai.google.dev/gemma) |
| **GPT-4 / GPT-4o** | Multilingual LLM with Lao coverage | [OpenAI](https://openai.com/) |

---

## Datasets & Corpora

### Part-of-Speech (POS) Tagging
| Dataset | Description | Link |
|---------|-------------|------|
| **SeqLabeling Corpus** | POS-tagged Lao corpus | [GitHub](https://github.com/FoVNull/SeqLabeling) |
| **Yunshan Cup 2020** | POS tagging competition corpus | [GitHub](https://github.com/GKLMIP/Yunshan-Cup-2020) |

### Dictionaries & Lexicons
| Resource | Description | Link |
|----------|-------------|------|
| **MOPT Dictionary** | Ministry of Posts and Telecommunications Lao dictionary | [GitHub](https://github.com/google/language-resources/tree/master/third_party/lo_dictionary_by_mopt_laos) |
| **lo_spellcheck_dict** | Lao spell-check dictionary by Google | [GitHub](https://github.com/google/language-resources/tree/master/lo/data_sets) |
| **LaoNLP Lao-English Dictionary** | Built into the LaoNLP toolkit | [GitHub](https://github.com/wannaphong/laonlp) |

### Parallel Corpora
| Corpus | Language Pair | Size | Link |
|--------|--------------|------|------|
| **Thai-Lao Parallel Corpus** | TH ↔ LO | — | [GitHub](https://github.com/PyThaiNLP/Thai-Lao-Parallel-Corpus) |
| **Asian Language Treebank (ALT)** | Multi-lang parallel | — | [Website](https://www2.nict.go.jp/astrec-att/member/mutiyama/ALT/) |
| **Vietnamese-Lao Parallel Corpus** | VI ↔ LO | VLSP2023 + generated | [Kaggle](https://www.kaggle.com/) |
| **English-Lao Parallel Corpus** (DataoceanAI) | EN ↔ LO | ~1.5M sentence pairs | [DataoceanAI](https://www.dataoceanai.com/) |

### Monolingual Text Corpora
| Corpus | Description | Size | Link |
|--------|-------------|------|------|
| **CC100-Lao** | Commoncrawl-derived monolingual | ~63M words | [Metatext](https://metatext.io/) |
| **OSCAR** | Open Super-large Crawled Aggregated coRpus | Large | [Website](https://oscar-corpus.com/) |
| **Common Crawl** | Web crawl corpus | Massive | [Website](https://commoncrawl.org/) |
| **Multilingual Open Text (MOT)** | Multi-language text corpus | — | [GitHub](https://github.com/bltlab/mot) |
| **SEAlang Library Lao Corpus** | Monolingual Lao texts from internet | — | [Website](http://www.sealang.net/) |
| **loTenTen (Sketch Engine)** | Lao web corpus from internet + Wikipedia | — | [Sketch Engine](https://www.sketchengine.eu/) |
| **LaoCORPUS** | ~100K manually tagged words for word segmentation | ~100K words | [ResearchGate](https://www.researchgate.net/) |

### Speech Datasets
| Dataset | Task | Link |
|---------|------|------|
| **FLEURS** (Google) | Speech recognition + language ID | [Hugging Face](https://huggingface.co/datasets/google/fleurs) |
| **IARPA Babel Lao Language Pack** | Speech/language corpus | [LDC](https://catalog.ldc.upenn.edu/) |
| **Common Voice** (Mozilla) | Crowdsourced speech data | [Website](https://commonvoice.mozilla.org/) |

### Text Classification
| Dataset | Description | Link |
|---------|-------------|------|
| **Lao News Classification** | Lao news articles categorized by topic | [Hugging Face](https://huggingface.co/datasets/wannaphong/LaoNewsClassification) |
| **LaoPLM Text Classification Dataset** | Created alongside LaoPLM models | [Hugging Face](https://huggingface.co/GKLMIP/) |

### OCR Datasets
| Dataset | Description | Link |
|---------|-------------|------|
| **Lao Character Image Dataset** | Images of 44 Lao characters (consonants, vowels, tone marks) | [Kaggle](https://www.kaggle.com/) |

---

## Word Segmentation & Tokenization

Lao has no spaces between words, making segmentation a fundamental challenge.

### Approaches
| Method | Technique | Key Tools |
|--------|-----------|-----------|
| **Dictionary-Based** | Longest Matching (LM), Maximal Matching (MM) | LaoNLP, laonlp-enhanced |
| **CRF-Based** | Conditional Random Fields trained on tagged corpora | LaoWS (F1: 79.36%) |
| **Neural** | Deep learning models (BiLSTM, Transformers) | LaoPLM tokenizer |
| **SentencePiece** | Subword tokenization for pre-training | GKLMIP models |
| **Hybrid** | Dictionary + ML + NER combined | Research prototypes |

### Dedicated Tools
| Tool | Method | Link |
|------|--------|------|
| **LaoNLP tokenizer** | Multiple algorithms | [PyPI](https://pypi.org/project/laonlp/) |
| **LaoWS** | CRF on LaoCORPUS (~100K words) | [ResearchGate](https://www.researchgate.net/) |
| **laonlp-enhanced** | Maximal matching dictionary-based | [Hugging Face](https://huggingface.co/laoNLP/laonlp-enhanced) |
| **Chamkho** | Multi-language segmentation | [GitHub](https://github.com/veer66/chamkho) |
| **GKLMIP Lao Tokenizer** | SentencePiece model | [GitHub](https://github.com/GKLMIP/Pretrained-Models-For-Laos) |

---

## Machine Translation

### Research & Models
| System | Language Pair | Technique | Link |
|--------|--------------|-----------|------|
| **Lao-Chinese NMT** | LO ↔ ZH | Transfer learning with pivot (Thai/English) | [Research](https://www.cipsc.org.cn/) |
| **Lao-Vietnamese NMT** | LO ↔ VI | T5 Transformer-based | [Hugging Face](https://huggingface.co/) |
| **Thai-Lao NMT** | TH ↔ LO | Similarity lexicon approach | [ResearchGate](https://www.researchgate.net/) |
| **Multi-pivot Chinese-Lao** | ZH → LO | English + Thai pivot via Transformer | [IEEE](https://ieeexplore.ieee.org/) |

### Commercial Translation Services with Lao Support
- [Google Translate](https://translate.google.com/) — LO support
- [Microsoft Translator](https://www.microsoft.com/en-us/translator/) — LO support
- [Yandex Translate](https://translate.yandex.com/) — LO support
- [Lingvanex Translate](https://lingvanex.com/) — LO support
- [DeepL](https://www.deepl.com/) — Limited LO support
- [OpenL](https://openl.io/) — AI-powered EN ↔ LO

---

## Speech (ASR & TTS)

### Automatic Speech Recognition (ASR)
| Model | Architecture | Performance | Link |
|-------|-------------|-------------|------|
| **XLSR-53 Lao ASR** (SiangLao) | XLSR-53 fine-tuned | CER: 16.22% | [Hugging Face](https://huggingface.co/SiangLao/) |
| **XLS-R-300M Lao ASR** (SiangLao) | XLS-R-300M fine-tuned | CER: 15.14% | [Hugging Face](https://huggingface.co/SiangLao/) |
| **HuBERT-Large Lao ASR** (SiangLao) | HuBERT fine-tuned | CER: 25.37% | [Hugging Face](https://huggingface.co/SiangLao/) |
| **Whisper** (OpenAI) | Encoder-Decoder Transformer | ~100 languages | [GitHub](https://github.com/openai/whisper) |
| **ElevenLabs Scribe** | Proprietary | WER: 3.1% (FLEURS), 5.5% (Common Voice) | [Website](https://elevenlabs.io/) |
| **wav2vec 2.0** | Self-supervised | Fine-tunable for Lao | [Hugging Face](https://huggingface.co/) |

### Text-to-Speech (TTS)
| Model / Service | Type | Link |
|----------------|------|------|
| **Facebook MMS TTS Lao** | Open-source neural TTS | [Hugging Face](https://huggingface.co/facebook/mms-tts-lao) |
| **Narakeet** | Commercial AI voices (male/female) | [Website](https://www.narakeet.com/) |
| **Crikk** | Free online TTS (voices: Keomany, Chanthavong) | [Website](https://crikk.com/) |
| **LOVO AI** | Professional Lao voiceovers | [Website](https://lovo.ai/) |
| **Speakatoo** | Adjustable speed/pitch/volume | [Website](https://speakatoo.com/) |
| **Maestra** | Free TTS + voice cloning | [Website](https://maestra.ai/) |
| **TTSFree** | Free online Lao TTS | [Website](https://ttsfree.com/) |

---

## OCR (Optical Character Recognition)

| Tool | Type | Link |
|------|------|------|
| **Google Cloud Vision API** | API (TEXT_DETECTION + DOCUMENT_TEXT_DETECTION) | [Website](https://cloud.google.com/vision/) |
| **Tesseract OCR** | Open-source (with Lao language pack) | [GitHub](https://github.com/tesseract-ocr/tesseract) |
| **PaddleOCR** | Open-source, multi-language | [GitHub](https://github.com/PaddlePaddle/PaddleOCR) |
| **Souliyo Scan - LAO OCR** | iOS app (Saysettha OT, Phetsarath OT fonts) | [App Store](https://apps.apple.com/) |
| **i2OCR** | Free online OCR for Lao | [Website](https://www.i2ocr.com/) |
| **IronOCR** | .NET library (126 languages including Lao) | [Website](https://ironsoftware.com/) |
| **EasyOCR** | Python library with Lao support | [GitHub](https://github.com/JaidedAI/EasyOCR) |

---

## Named Entity Recognition (NER)

> ⚠️ **Status:** Lao NER is still an emerging area with limited dedicated tools.

- Lao NER faces challenges due to lack of word delimiters and limited annotated data
- **LaoNLP** provides basic POS tagging that can support NER pipelines
- **Lingvanex** offers commercial NER for Lao
- **LaoPLM** models can be fine-tuned for NER tasks
- Research explores CRF-based and transformer-based approaches

---

## Sentiment Analysis

> ⚠️ **Status:** Lao sentiment analysis is in early development.

### Approaches Being Explored
- **Lexicon-based:** Predefined word-sentiment mappings
- **Machine Learning:** SVM/Random Forest with labeled data
- **Deep Learning:** Fine-tuning BERT/ELECTRA (LaoPLM) for sentiment
- **Data Augmentation:** Techniques to expand limited Lao sentiment datasets

### Available Resources
- **Lingvanex Sentiment Analysis** — Commercial API for Lao
- **LaoPLM models** — Can be fine-tuned for sentiment classification
- Active research on data augmentation for low-resource sentiment analysis ([MDPI](https://www.mdpi.com/))

---

## Benchmarks

| Benchmark | Description | Size | Link |
|-----------|-------------|------|------|
| **LaoBench** | First large-scale multidimensional benchmark for Lao LLMs: knowledge application, K12 education, bilingual translation (LO↔ZH↔EN) | 17,000+ samples | [ResearchGate](https://www.researchgate.net/) |
| **FLEURS** | Automatic speech recognition benchmark (incl. Lao) | — | [Hugging Face](https://huggingface.co/datasets/google/fleurs) |

---

## Unicode, Fonts & Input Methods

### Fonts
| Font | Description | Link |
|------|-------------|------|
| **Phetsarath OT** | Standard Lao Unicode OpenType font | Bundled with OS/Lao Script |
| **Saysettha OT** | Common Lao Unicode font | Bundled with OS/Lao Script |
| **Noto Sans Lao** | Google's open-source Lao font | [Google Fonts](https://fonts.google.com/noto/specimen/Noto+Sans+Lao) |

### Keyboard & Input Methods
| Tool | Platform | Type | Link |
|------|----------|------|------|
| **Lao Script for Windows** | Windows | Phonetic + standard keyboards, includes fonts | [Website](https://www.laoscript.net/) |
| **Lao Script for Mac** | macOS | Phonetic + standard keyboards | [Website](https://www.laoscript.net/) |
| **Keyman Lao Phonetic** | Cross-platform | Phonetic input method | [Website](https://keyman.com/) |
| **Windows Lao Keyboard** | Windows | Built-in (Settings → Language) | [Microsoft](https://www.microsoft.com/) |
| **macOS Lao Input** | macOS | Built-in (System Settings → Keyboard) | — |

### Unicode Resources
- [Unicode Lao Block (U+0E80–U+0EFF)](https://unicode.org/charts/PDF/U0E80.pdf)
- [Google Language Resources for Lao](https://github.com/google/language-resources)

---

## Research Papers

### Foundational Papers
| Year | Title | Venue | Link |
|------|-------|-------|------|
| 2022 | **LaoPLM: Pre-trained Language Models for Lao** | ACL 2022 | [Paper](https://arxiv.org/abs/2110.05896) · [ACL](https://aclanthology.org/) |
| 2023 | **LaoBench: Multidimensional Benchmark for Lao LLMs** | — | [ResearchGate](https://www.researchgate.net/) |

### Word Segmentation
| Year | Title | Notes | Link |
|------|-------|-------|------|
| — | **Lao Word Segmentation using CRF** | LaoWS model, LaoCORPUS (100K words), F1: 79.36% | [ResearchGate](https://www.researchgate.net/) |
| — | **Dictionary-based Lao Word Segmentation** | Longest/Maximal Matching approaches | [CLE](https://www.cle.org.pk/) |
| — | **Hybrid Word Segmentation with NER** | Dictionary + ML combined | [IEEE](https://ieeexplore.ieee.org/) |

### Machine Translation
| Year | Title | Notes | Link |
|------|-------|-------|------|
| — | **Transfer Learning for Lao-Chinese NMT** | Pivot language approach (Thai/English) | [Research](https://www.academax.com/) |
| — | **Multi-pivot Chinese-Lao NMT** | English + Thai pivot | [IEEE](https://ieeexplore.ieee.org/) |
| — | **Similarity Lexicon for Thai-Lao NMT** | Leveraging language similarity | [ResearchGate](https://www.researchgate.net/) |
| — | **Lao-Vietnamese NMT with T5** | Transformer-based | [Hugging Face](https://huggingface.co/) |

### Speech
| Year | Title | Notes | Link |
|------|-------|-------|------|
| — | **XLSR-53 / XLS-R-300M for Lao ASR** | Fine-tuned models by SiangLao | [Hugging Face](https://huggingface.co/SiangLao/) |
| 2023 | **Massively Multilingual Speech (MMS)** | Facebook's MMS including Lao TTS/ASR | [Paper](https://arxiv.org/abs/2305.13516) |

---

## Conferences & Workshops

Relevant venues for Lao and low-resource NLP research:

| Event | Focus | Link |
|-------|-------|------|
| **LoResMT** | Machine Translation of Low-Resource Languages | [ACL Anthology](https://aclanthology.org/) |
| **LoResLM** (COLING 2025) | Language Models for Low-Resource Languages | [Website](https://loreslm.github.io/) |
| **LowResNLP** (RANLP 2025) | Advancing NLP for Low-Resource Languages | [Website](https://aclweb.org/) |
| **ACL** | Annual Meeting of the Association for Computational Linguistics | [Website](https://aclweb.org/) |
| **EMNLP** | Empirical Methods in Natural Language Processing | [Website](https://aclweb.org/) |
| **COLING** | International Conference on Computational Linguistics | [Website](https://coling2025.org/) |

---

## Organizations & Groups

| Organization | Focus | Link |
|-------------|-------|------|
| **GKLMIP** (Kunming University) | Lao pre-trained models research | [Hugging Face](https://huggingface.co/GKLMIP/) |
| **SiangLao** | Lao ASR models | [Hugging Face](https://huggingface.co/SiangLao/) |
| **PyThaiNLP** | Thai NLP (includes Thai-Lao resources) | [GitHub](https://github.com/PyThaiNLP/) |
| **National University of Laos (NUOL)** | Lao LLM development (with SX Group) | — |
| **Google Language Resources** | Lao dictionary + spell-check | [GitHub](https://github.com/google/language-resources) |

---

## Contributing

Contributions are welcome! Please submit a pull request or open an issue if you know of any resources not listed here.

### How to Contribute
1. Fork this repository
2. Add your resource to the appropriate section
3. Include: **name**, **description**, and **link** (GitHub, paper, website, etc.)
4. Submit a pull request

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

This list is released under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).