# CU6051NP AI Coursework Datasets

**Student:** Apeel Raj Adhikari (`24059180`)  
**Module:** CU6051NP — Artificial Intelligence  

This repository contains the two unmodified source datasets inside [`database/`](database/) for CU6051NP AI coursework. No cleaning, modification, code, diagrams, or report files are included at this stage.

## Datasets

### 1. OpenSLR SLR54 — Nepali Text Transcripts
- **Location:** `database/openslr_slr54/utt_spk_text.tsv` (10.4 MB, 157,905 lines)
- **Original Source:** [OpenSLR SLR54 — Large Nepali ASR Training Data Set](https://www.openslr.org/54/) (`https://openslr.trmal.net/resources/54/utt_spk_text.tsv`)
- **License:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

### 2. Aksharantar — Nepali Transliteration Dataset
- **Location:**
  - `database/aksharantar_nep/aksharantar_nep.zip` (66.9 MB; full unmodified archive containing `nep_train.json`, `nep_valid.json`, and `nep_test.json` — kept compressed because the unzipped `nep_train.json` is ~387 MB and exceeds GitHub's 100 MB per-file limit)
  - `database/aksharantar_nep/nep_valid.json` (419 KB, 2,804 entries — extracted for convenience)
  - `database/aksharantar_nep/nep_test.json` (495 KB, 4,101 entries — extracted for convenience)
- **Original Source:** [AI4Bharat / AIKosh Aksharantar](https://huggingface.co/datasets/ai4bharat/Aksharantar) (`https://huggingface.co/datasets/ai4bharat/Aksharantar/resolve/main/nep.zip`)
- **License:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
