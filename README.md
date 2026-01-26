# Swiss-AI Romansh Processing Scripts

Utilities and scripts used for building and analysing Rumantsch datasets for **pretraining** and **SFT** for Apertus (https://www.swiss-ai.org/apertus).  
The repo includes helpers to convert data to chat formats, create Hugging Face datasets, compute token statistics, and generate/score synthetic SFT pairs, clean and preprocess data.
Note that this pipeline has been used for https://huggingface.co/datasets/swiss-ai/apertus-posttrain-romansh and https://huggingface.co/datasets/swiss-ai/apertus-pretrain-romansh.

---
## Repository structure

```
Swiss-AI-Romansh-Scripts/
├─ Human_SFT_Scripts/
│  ├─ convert_to_chat_format.py
│  ├─ create_hf_dataset.py
├─ Pretraining_Scripts/
│  ├─ interleave_jsonl_bilingual.py
│  ├─ jsonl_reader.py
│  ├─ token_stats_calculator.py
│  └─ universal_jsonl_builder.py
├─ Synthetic_SFT_Scripts/
│  ├─ dictionary_sft.py
│  ├─ idiom_identification_sft.py
│  ├─ translation_sft_idiom.py
│  ├─ translation_sft_quality_scoring.py
│  └─ translation_sft_RG.py
├─ requirements.txt
├─ .gitignore
```
---

## Quick start (step‑by‑step)

### 1) Clone or create the repo locally
```bash
git clone https://github.com/swiss-ai/Swiss-AI-Romansh-Scripts.git
cd Swiss-AI_Rumansh_Scripts
```

### 2) Create and activate a virtual environment
```bash
# macOS/Linux
python -m venv venv
source venv/bin/activate

# Windows PowerShell
# python -m venv venv
# .\venv\Scripts\Activate
```

### 3) Install Python dependencies from the requirementsfile


```bash
pip install -r requirements.txt
```

### 5) (Optional) Set API keys
Some synthetic generation or scoring scripts call external APIs (e.g. OpenAI).  
Export your key as an environment variable:

```bash
# macOS/Linux
export OPENAI_API_KEY="sk-..."
# Windows PowerShell
# setx OPENAI_API_KEY "sk-..."
```

---

##  Typical workflows

### A) Convert raw data to chat format (human SFT prep)
Target: Convert to JSONL from different kinds of input data
```bash
# See options
python Human_SFT_Scripts/convert_to_chat_format.py -h

# Example pattern
python Human_SFT_Scripts/convert_to_chat_format.py \
  --input data/raw.jsonl \
  --output data/chat_train.jsonl \
  --system-prompt "You are a helpful assistant for Rumantsch." \
  --max-turns 6
```

### B) Build a Hugging Face dataset from local files
```bash
python Human_SFT_Scripts/create_hf_dataset.py -h

# Example pattern
python Human_SFT_Scripts/create_hf_dataset.py \
  --input data/chat_train.jsonl \
  --repo-id your-hf-username/rumantsch-sft \
  --push-to-hub
```
### C) Universal JSONL builder (pretraining)
Aggregate multiple data files from differnt sources into a unified gunzipped JSONL file for pertaining.
```bash
python Pretraining_Scripts/universal_jsonl_builder.py -h

# Example pattern
python Pretraining_Scripts/universal_jsonl_builder.py \
  --type json \
  --src data/corpus1/*.jsonl data/corpus2/*.jsonl \
  --out data/pretrain_corpus.jsonl.gz
```
### D) Interleaver for aligned translations
Create a gunzipped JSONL file with paragraph-by-paragraph interleavings of aligned translations for synthetic data augmentation.
```bash
python Pretraining_Scripts/interleave_jsonl_bilingual.py -h

# Example pattern
python Pretraining_Scripts/interleave_jsonl_bilingual.py \
  --src data/pretrain_corpus.jsonl.gz \
  --out data/interleaved_roh_de.jsonl.gz

```
### E) Quick JSONL inspection
```bash
python Pretraining_Scripts/jsonl_reader.py -h

# Example pattern
python Pretraining_Scripts/jsonl_reader.py \
  --input data/pretrain_corpus.jsonl \
  --head 5
```

### F) Token statistics 
```bash
python Pretraining_Scripts/token_stats_calculator.py -h

# Example pattern
python Pretraining_Scripts/token_stats_calculator.py \
  --input data/pretrain_corpus.jsonl \
  --tokenizer "gpt2" \
  --sample 10000 \
  --report out/token_stats.md
```

### G) Synthetic SFT generation & scoring
> The following scripts help create and assess synthetic pairs (prompt/response, translations, idioms, etc.). Check `-h` for exact parameters.

```bash
# Dictionary-style SFT creation
python Synthetic_SFT_Scripts/dictionary_sft.py -h

# Idiom identification data
python Synthetic_SFT_Scripts/idiom_identification_sft.py -h

# Translation with idiom awareness
python Synthetic_SFT_Scripts/translation_sft_idiom.py -h

# Translation quality scoring
python Synthetic_SFT_Scripts/translation_sft_quality_scoring.py -h

# Rule-guided / rubric-based generation or filtering
python Synthetic_SFT_Scripts/translation_sft_RG.py -h
```

---

##  Data layout tips

- Prefer **JSONL** (one JSON object per line) for large corpora.  
- Keep raw sources under `data/raw/` and derived artifacts under `data/processed/`.  
- Use stable field names like `{"text": "...", "lang": "roh", "meta": {...}}` for pretraining, and chat-style fields like:
  ```json
  {"messages":[
    {"role":"system","content":"..."},
    {"role":"user","content":"..."},
    {"role":"assistant","content":"..."}
  ]}
  ```


##  License
This project is licensed under the Apache License 2.0 – see the [LICENSE](./LICENSE) file for details.

## Contact
For questions or corrections, contact: niklasc@icloud.com.


---
