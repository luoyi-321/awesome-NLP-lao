# ຮຽນຮູ້ NLP ພາສາລາວ

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> ແຫຼ່ງຮຽນຮູ້ການປະມວນຜົນພາສາທຳມະຊາດ (NLP) ສຳລັບພາສາລາວ

ພາສາລາວເປັນພາສາທີ່ບໍ່ມີຊ່ອງຫວ່າງລະຫວ່າງຄຳ ເຮັດໃຫ້ການປະມວນຜົນມີຄວາມທ້າທາຍ. ລາຍການນີ້ຊ່ວຍໃຫ້ຄົນລາວຮຽນຮູ້ NLP ໄດ້ງ່າຍຂຶ້ນ.

---

## ສາລະບານ

- [NLP ແມ່ນຫຍັງ?](#nlp-ແມ່ນຫຍັງ)
- [ເລີ່ມຕົ້ນຮຽນ](#ເລີ່ມຕົ້ນຮຽນ)
- [ເຄື່ອງມື Python](#ເຄື່ອງມື-python)
- [ໂມເດວພາສາ](#ໂມເດວພາສາ)
- [ຊຸດຂໍ້ມູນ](#ຊຸດຂໍ້ມູນ)
- [ການຕັດຄຳ](#ການຕັດຄຳ)
- [ການແປພາສາ](#ການແປພາສາ)
- [ການຮັບຮູ້ສຽງ](#ການຮັບຮູ້ສຽງ)
- [ການອ່ານຕົວອັກສອນ OCR](#ການອ່ານຕົວອັກສອນ-ocr)
- [ຟອນ ແລະ ແປ້ນພິມ](#ຟອນ-ແລະ-ແປ້ນພິມ)
- [ບົດຄົ້ນຄວ້າ](#ບົດຄົ້ນຄວ້າ)
- [ອົງການ ແລະ ກຸ່ມ](#ອົງການ-ແລະ-ກຸ່ມ)

---

## NLP ແມ່ນຫຍັງ?

**NLP (Natural Language Processing)** ຫຼື ການປະມວນຜົນພາສາທຳມະຊາດ ແມ່ນການສອນຄອມພິວເຕີໃຫ້ເຂົ້າໃຈພາສາຂອງຄົນ.

### ສິ່ງທີ່ NLP ເຮັດໄດ້:
| ວຽກ | ຄຳອະທິບາຍ | ຕົວຢ່າງ |
|-----|-----------|---------|
| **ຕັດຄຳ** | ແຍກປະໂຫຍກອອກເປັນຄຳ | "ສະບາຍດີ" → "ສະບາຍ" + "ດີ" |
| **ແປພາສາ** | ແປຈາກພາສາໜຶ່ງໄປອີກພາສາ | ລາວ → ໄທ, ລາວ → ອັງກິດ |
| **ຮັບຮູ້ສຽງ** | ປ່ຽນສຽງເວົ້າເປັນຕົວໜັງສື | ເວົ້າ "ສະບາຍດີ" → ພິມ "ສະບາຍດີ" |
| **ອ່ານຮູບ** | ອ່ານຕົວໜັງສືຈາກຮູບພາບ | ຖ່າຍຮູບເອກະສານ → ໄດ້ຂໍ້ຄວາມ |
| **ວິເຄາະຄວາມຮູ້ສຶກ** | ເຂົ້າໃຈອາລົມຈາກຂໍ້ຄວາມ | "ດີໃຈຫຼາຍ" → ຄວາມຮູ້ສຶກບວກ |

---

## ເລີ່ມຕົ້ນຮຽນ

### ຂັ້ນຕອນທີ 1: ຕິດຕັ້ງ Python
ດາວໂຫຼດ Python ຈາກ [python.org](https://www.python.org/downloads/)

### ຂັ້ນຕອນທີ 2: ຕິດຕັ້ງ LaoNLP
```bash
pip install laonlp
```

### ຂັ້ນຕອນທີ 3: ທົດລອງໃຊ້
```python
from laonlp.tokenize import word_tokenize

# ຕັດຄຳພາສາລາວ
text = "ສະບາຍດີຊາວລາວ"
words = word_tokenize(text)
print(words)
# ຜົນໄດ້ຮັບ: ['ສະບາຍດີ', 'ຊາວ', 'ລາວ']
```

### ຂັ້ນຕອນທີ 4: ລອງ POS Tagging (ລະບຸປະເພດຄຳ)
```python
from laonlp.tokenize import word_tokenize
from laonlp import pos_tag

text = "ຂ້ອຍກິນເຂົ້າ"
# ຕ້ອງຕັດຄຳກ່ອນ ແລ້ວຈຶ່ງສົ່ງໃຫ້ pos_tag
words = word_tokenize(text)
result = pos_tag(words)
print(result)
# ຜົນໄດ້ຮັບ: [('ຂ້ອຍ', 'PRS'), ('ກິນເຂົ້າ', 'V')]
# PRS = ຄຳສັບພະນາມ, V = ຄຳກິລິຍາ
```

> ⚠️ **ໝາຍເຫດ:**
> - `pos_tag()` ຕ້ອງການ list ຂອງຄຳ, ບໍ່ແມ່ນ string. ຖ້າສົ່ງ string ໂດຍກົງ ມັນຈະ tag ແຕ່ລະຕົວອັກສອນແຍກກັນ.
> - ການຕັດຄຳ ແລະ POS tagging ຂອງ LaoNLP ຍັງມີຂໍ້ຈຳກັດ - ບາງຄັ້ງຕັດຄຳບໍ່ຖືກຕ້ອງ (ເຊັ່ນ "ກິນເຂົ້າ" ຄວນແຍກເປັນ "ກິນ" + "ເຂົ້າ") ເພາະເຄື່ອງມື NLP ພາສາລາວຍັງຢູ່ໃນຂັ້ນຕອນການພັດທະນາ.

---

## ເຄື່ອງມື Python

### LaoNLP - ເຄື່ອງມືຫຼັກ
| ຟັງຊັນ | Import | ຄຳອະທິບາຍ |
|--------|--------|-----------|
| `word_tokenize()` | `from laonlp.tokenize import word_tokenize` | ຕັດຄຳ |
| `syllable_tokenize()` | `from laonlp.tokenize import syllable_tokenize` | ຕັດພະຍາງ |
| `pos_tag()` | `from laonlp import pos_tag` | ລະບຸປະເພດຄຳ (ຕ້ອງຕັດຄຳກ່ອນ) |
| `lao2thai_script()` | `from laonlp.transliterate import lao2thai_script` | ຖອດຕົວອັກສອນ ລາວ→ໄທ (ບໍ່ແມ່ນແປ) |
| `thai2lao_script()` | `from laonlp.transliterate import thai2lao_script` | ຖອດຕົວອັກສອນ ໄທ→ລາວ (ບໍ່ແມ່ນແປ) |

> ⚠️ API ອາດປ່ຽນແປງຕາມເວີຊັນ. ກວດເບິ່ງ: `pip show laonlp`

**ລິ້ງ:** [GitHub](https://github.com/wannaphong/laonlp) · [PyPI](https://pypi.org/project/laonlp/)

### ເຄື່ອງມືອື່ນໆ
| ຊື່ | ຄຳອະທິບາຍ | ລິ້ງ |
|-----|-----------|------|
| **Chamkho** | ຕັດຄຳລາວ, ໄທ, ຂະແມ, ມຽນມາ | [GitHub](https://github.com/veer66/chamkho) |
| **ICU** | ປະມວນຜົນ Unicode ລາວ | [Website](https://icu.unicode.org/) |

---

## ໂມເດວພາສາ

### ໂມເດວສຳລັບລາວ
| ໂມເດວ | ປະເພດ | ລາຍລະອຽດ | ລິ້ງ |
|-------|-------|-----------|------|
| **LaoPLM** | BERT | ໂມເດວລາວໂດຍສະເພາະ | [Hugging Face](https://huggingface.co/GKLMIP/) |
| **XLM-RoBERTa** | RoBERTa | ຮອງຮັບ 100+ ພາສາລວມລາວ | [Hugging Face](https://huggingface.co/xlm-roberta-base) |
| **mT5** | T5 | ຮອງຮັບ 101 ພາສາລວມລາວ | [Hugging Face](https://huggingface.co/google/mt5-base) |

### ໂມເດວຂະໜາດໃຫຍ່ (LLM)
| ໂມເດວ | ໝາຍເຫດ | ລິ້ງ |
|-------|--------|------|
| **Lao LLM** | ໂຄງການ ມລ + SX Group (2025) | ກຳລັງພັດທະນາ |
| **GPT-4** | ຮອງຮັບພາສາລາວ | [OpenAI](https://openai.com/) |
| **Gemma** | Google, ຮອງຮັບ 140+ ພາສາ | [Google](https://ai.google.dev/gemma) |

---

## ຊຸດຂໍ້ມູນ

### ຊຸດຂໍ້ມູນຂໍ້ຄວາມ
| ຊື່ | ຄຳອະທິບາຍ | ລິ້ງ |
|-----|-----------|------|
| **Yunshan Cup 2020** | ຂໍ້ມູນ POS tagging | [GitHub](https://github.com/GKLMIP/Yunshan-Cup-2020) |
| **MOPT Dictionary** | ວັດຈະນານຸກົມລາວ | [GitHub](https://github.com/google/language-resources) |
| **Thai-Lao Corpus** | ຂໍ້ມູນຄູ່ ໄທ-ລາວ | [GitHub](https://github.com/PyThaiNLP/Thai-Lao-Parallel-Corpus) |
| **CC100-Lao** | ຂໍ້ຄວາມລາວ ~63 ລ້ານຄຳ | [Metatext](https://metatext.io/) |

### ຊຸດຂໍ້ມູນສຽງ
| ຊື່ | ຄຳອະທິບາຍ | ລິ້ງ |
|-----|-----------|------|
| **FLEURS** | ຂໍ້ມູນສຽງຈາກ Google | [Hugging Face](https://huggingface.co/datasets/google/fleurs) |
| **Common Voice** | ຂໍ້ມູນສຽງຈາກ Mozilla | [Website](https://commonvoice.mozilla.org/) |

---

## ການຕັດຄຳ

ພາສາລາວບໍ່ມີຊ່ອງຫວ່າງລະຫວ່າງຄຳ ຈຶ່ງຕ້ອງໃຊ້ເຕັກນິກພິເສດ.

### ວິທີການຕັດຄຳ
| ວິທີ | ຄຳອະທິບາຍ | ເຄື່ອງມື |
|------|-----------|---------|
| **ໃຊ້ວັດຈະນານຸກົມ** | ຈັບຄູ່ກັບລາຍຄຳໃນວັດຈະນານຸກົມ | LaoNLP |
| **Machine Learning** | ໃຊ້ CRF ຮຽນຮູ້ຈາກຂໍ້ມູນ | LaoWS |
| **Deep Learning** | ໃຊ້ Neural Network | LaoPLM |

### ຕົວຢ່າງການຕັດຄຳ
```python
from laonlp.tokenize import word_tokenize

# ຕົວຢ່າງ 1
print(word_tokenize("ຂ້ອຍຮັກປະເທດລາວ"))
# ['ຂ້ອຍ', 'ຮັກ', 'ປະເທດ', 'ລາວ']

# ຕົວຢ່າງ 2
print(word_tokenize("ນະຄອນຫຼວງວຽງຈັນ"))
# ['ນະຄອນຫຼວງ', 'ວຽງຈັນ']
```

---

## ການແປພາສາ

### ບໍລິການແປພາສາທີ່ຮອງຮັບລາວ
| ບໍລິການ | ລິ້ງ |
|---------|------|
| **Google Translate** | [translate.google.com](https://translate.google.com/) |
| **Microsoft Translator** | [microsoft.com/translator](https://www.microsoft.com/en-us/translator/) |
| **Yandex Translate** | [translate.yandex.com](https://translate.yandex.com/) |

### ການຖອດຕົວອັກສອນ ລາວ↔ໄທ ດ້ວຍ LaoNLP
```python
from laonlp.transliterate import lao2thai_script, thai2lao_script

# ລາວ → ໄທ
print(lao2thai_script("ສະບາຍດີ"))
# สะบาญดี

# ໄທ → ລາວ
print(thai2lao_script("สวัสดี"))
# ສວັສດີ
```

> ⚠️ **ໝາຍເຫດ:** ນີ້ແມ່ນການ **ຖອດຕົວອັກສອນ (Transliteration)** ບໍ່ແມ່ນການແປພາສາ. ມັນພຽງແຕ່ປ່ຽນຕົວໜັງສືຈາກລະບົບໜຶ່ງໄປອີກລະບົບໜຶ່ງ, ບໍ່ໄດ້ແປຄວາມໝາຍ.

---

## ການຮັບຮູ້ສຽງ

### ໂມເດວຮັບຮູ້ສຽງລາວ (ASR)
| ໂມເດວ | ປະສິດທິພາບ | ລິ້ງ |
|-------|------------|------|
| **XLS-R-300M** (SiangLao) | CER: 15.14% | [Hugging Face](https://huggingface.co/SiangLao/) |
| **XLSR-53** (SiangLao) | CER: 16.22% | [Hugging Face](https://huggingface.co/SiangLao/) |
| **Whisper** (OpenAI) | ຮອງຮັບ ~100 ພາສາ | [GitHub](https://github.com/openai/whisper) |

### ບໍລິການອ່ານຂໍ້ຄວາມ (TTS)
| ບໍລິການ | ປະເພດ | ລິ້ງ |
|---------|-------|------|
| **Facebook MMS TTS** | ຟຣີ, open-source | [Hugging Face](https://huggingface.co/facebook/mms-tts-lao) |
| **Crikk** | ຟຣີ, ອອນລາຍ | [Website](https://crikk.com/) |
| **TTSFree** | ຟຣີ, ອອນລາຍ | [Website](https://ttsfree.com/) |

### ຕົວຢ່າງໃຊ້ Whisper
```python
import whisper

model = whisper.load_model("base")
result = model.transcribe("audio_lao.mp3", language="lo")
print(result["text"])
```

---

## ການອ່ານຕົວອັກສອນ OCR

| ເຄື່ອງມື | ປະເພດ | ລິ້ງ |
|---------|-------|------|
| **Tesseract** | ຟຣີ, open-source | [GitHub](https://github.com/tesseract-ocr/tesseract) |
| **EasyOCR** | Python, ງ່າຍໃຊ້ | [GitHub](https://github.com/JaidedAI/EasyOCR) |
| **PaddleOCR** | ຟຣີ, ແມ່ນຍຳສູງ | [GitHub](https://github.com/PaddlePaddle/PaddleOCR) |
| **Google Cloud Vision** | API, ເສຍຄ່າ | [Website](https://cloud.google.com/vision/) |

### ຕົວຢ່າງໃຊ້ EasyOCR
```python
import easyocr

reader = easyocr.Reader(['lo'])  # 'lo' = ລາວ
result = reader.readtext('image.png')
for detection in result:
    print(detection[1])  # ພິມຂໍ້ຄວາມທີ່ອ່ານໄດ້
```

---

## ຟອນ ແລະ ແປ້ນພິມ

### ຟອນລາວ
| ຟອນ | ຄຳອະທິບາຍ | ລິ້ງ |
|-----|-----------|------|
| **Phetsarath OT** | ຟອນມາດຕະຖານ | ຕິດມາກັບ OS |
| **Saysettha OT** | ຟອນທົ່ວໄປ | ຕິດມາກັບ OS |
| **Noto Sans Lao** | ຟອນຈາກ Google | [Google Fonts](https://fonts.google.com/noto/specimen/Noto+Sans+Lao) |

### ແປ້ນພິມລາວ
| ເຄື່ອງມື | ແພລດຟອມ | ລິ້ງ |
|---------|----------|------|
| **Lao Script** | Windows/Mac | [laoscript.net](https://www.laoscript.net/) |
| **Keyman** | ທຸກແພລດຟອມ | [keyman.com](https://keyman.com/) |

### Unicode ລາວ
- ຕົວອັກສອນລາວຢູ່ໃນ Unicode Block: U+0E80–U+0EFF
- [ເບິ່ງແຜນທີ່ Unicode ລາວ](https://unicode.org/charts/PDF/U0E80.pdf)

---

## ບົດຄົ້ນຄວ້າ

### ບົດຄົ້ນຄວ້າສຳຄັນ
| ປີ | ຫົວຂໍ້ | ລິ້ງ |
|----|-------|------|
| 2022 | **LaoPLM: Pre-trained Language Models for Lao** | [Paper](https://arxiv.org/abs/2110.05896) |
| 2023 | **LaoBench: Benchmark for Lao LLMs** | [ResearchGate](https://www.researchgate.net/) |
| 2023 | **Massively Multilingual Speech (MMS)** | [Paper](https://arxiv.org/abs/2305.13516) |

### ກອງປະຊຸມທີ່ກ່ຽວຂ້ອງ
| ຊື່ | ຫົວຂໍ້ | ລິ້ງ |
|-----|-------|------|
| **LoResMT** | ການແປພາສາຊັບພະຍາກອນຕ່ຳ | [ACL](https://aclanthology.org/) |
| **LoResLM** | ໂມເດວພາສາຊັບພະຍາກອນຕ່ຳ | [Website](https://loreslm.github.io/) |

---

## ອົງການ ແລະ ກຸ່ມ

| ອົງການ | ວຽກງານ | ລິ້ງ |
|--------|--------|------|
| **GKLMIP** | ພັດທະນາ LaoPLM | [Hugging Face](https://huggingface.co/GKLMIP/) |
| **SiangLao** | ໂມເດວຮັບຮູ້ສຽງລາວ | [Hugging Face](https://huggingface.co/SiangLao/) |
| **PyThaiNLP** | ເຄື່ອງມື NLP ໄທ-ລາວ | [GitHub](https://github.com/PyThaiNLP/) |
| **ມລ (NUOL)** | ພັດທະນາ Lao LLM | — |

---

## ປະກອບສ່ວນ

ຍິນດີຕ້ອນຮັບການປະກອບສ່ວນ! ກະລຸນາ:

1. Fork ໂປຣເຈັກນີ້
2. ເພີ່ມຊັບພະຍາກອນໃໝ່
3. ສົ່ງ Pull Request

---

## ໃບອະນຸຍາດ

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

ລາຍການນີ້ເປັນ Public Domain ພາຍໃຕ້ [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
