# Poet-1 (`poet-1`)

**A 15M-parameter storytelling language model trained from scratch on TinyStories.**

Poet-1 is an ultra-lightweight narrative language model developed under **AIBuiltAI** (the parent organization behind **[OpenBird](https://github.com/tayzeisawesome/openbird-llm)**). Trained on the **TinyStories** dataset (`roneneldan/TinyStories`) with a custom-trained tokenizer, Poet-1 demonstrates coherent, imaginative short-story generation at just 15M parameters on consumer hardware (tested on a single **6 GB NVIDIA RTX 3050**).

## Highlights
* **Ultra-Compact Architecture (~15M Parameters):** Fits comfortably under 1 GB of VRAM during inference and trains rapidly on entry-level GPUs.
* **Trained on TinyStories:** Pre-trained from scratch on clean, narrative English stories (`story_data.txt`) to achieve strong grammatical fluency and story structure at tiny scale.
* **Custom Trained Tokenizer (`story_tokenizer.json`):** Tailored directly to storytelling vocabulary so model weights go into narrative reasoning rather than oversized embedding tables.
* **Single-Script Pipeline (`poet_story_llm-v5.py`):** Handles dataset preparation, tokenizer training, model training, and interactive story generation.

## Quickstart

### 1. Clone & Install
```bash
git clone https://github.com/tayzeisawesome/poet-1latest 
cd poet-1
pip install -r requirements.txt
```
*(Install CUDA-enabled PyTorch if running on an NVIDIA GPU.)*

### 2. Run Training & Story Generation
```bash
python poet_story_llm-v5.py
```

## License & What's Included
* **Open-Source (MIT License):** `poet_story_llm-v5.py`, `requirements.txt`, and documentation are free to fork, modify, and train on your own hardware.
* **Excluded (Private / Gitignored):** Pre-trained weights (`poet_story_15m.pt`), raw training corpora (`story_data.txt`), and generated tokenizer files (`story_tokenizer.json`) are excluded from this repository.

## Related Projects
* **[OpenBird (`openbird-llm`)](https://github.com/tayzeisawesome/openbird-llm):** Autonomous MCP research lab and multi-turn conversational LLM training framework (20M–330M parameters) by **AIBuiltAI**.

