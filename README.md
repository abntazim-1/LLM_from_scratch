# LLM From Scratch

This project implements a **GPT-style Large Language Model (LLM) from scratch** using PyTorch.
The goal is to understand and build the **core architecture, training pipeline, and inference loop**
of modern LLMs without relying on pre-trained models.

---

## Features

- Decoder-only Transformer architecture
- Custom tokenizer (SentencePiece / BPE)
- Causal self-attention with KV caching
- Mixed-precision training (FP16 / BF16)
- Scalable training loop (single or multi-GPU)
- Clean, modular, research-friendly codebase

---

## Project Structure

├── data/ # Raw and processed datasets
├── tokenizer/ # Tokenizer training & configs
├── model/ # Transformer model implementation
├── train.py # Training loop
├── eval.py # Evaluation scripts
├── inference.py # Text generation
├── configs/ # YAML configuration files
├── requirements.txt
└── README.md




---

## Setup

```bash
pip install -r requirements.txt

python train.py --config configs/train.yaml


python inference.py --prompt "Once upon a time"


