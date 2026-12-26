# Transformer Learning Resources

This repository contains curated learning resources about the Transformer architecture, including:

## 1. Original Paper
- **"Attention Is All You Need"** - Vaswani et al., NeurIPS 2017
- arXiv: [1706.03762](https://arxiv.org/abs/1706.03762)
- DOI: [10.48550/arxiv.1706.03762](https://doi.org/10.48550/arxiv.1706.03762)

## 2. Illustrated Guides & University Courseware
- **Jay Alammar — The Illustrated Transformer**: Interactive visualization of self-attention, multi-head attention, positional encoding, and more
  - <https://jalammar.github.io/illustrated-transformer/>
- **CMU S25 — Lecture 10: Attention Mechanisms and Transformers** (André Martins et al., Winter 2025)
  - PDF: <https://fenix.tecnico.ulisboa.pt/downloadFile/3378318195827521/lecture_10.pdf>
- **Stanford CS224N — Lecture 5: Attention and Transformers** (Diyi Yang, 2026)
  - PDF: <https://web.stanford.edu/class/archive/cs/cs224n/cs224n.1264/slides_w26/cs224n-2026-lecture05-transformers.pdf>
- **UPM — Métodos Generativos, 2025-2026** (Spain, based on Alammar)
  - PDF: <https://jorgedl.etsisi.upm.es/materiales/mg/02_05_Transformers.pdf>

## 3. YouTube Videos
- **Illustrated Guide to Transformers Neural Network (15 min)**: Step-by-step explanation of self-attention, multi-head, positional encoding
  - <https://www.youtube.com/watch?v=4Bdc55j80l8>
- **DeepLearning.ai — Transformer Architectures (Andrew Ng)**: Well-structured concepts for beginners
  - Playlist: <https://www.youtube.com/playlist?list=PLrG6Z8mJy Frontloader>
- **Jay Alammar on Transformers (video)**: Original author explaining core ideas
  - <https://www.youtube.com/watch?v=6Il3mlxns74>

## 4. Key Concepts Overview
- Query‑Key‑Value mechanism & scaled dot‑product attention
- Multi-head attention (8 heads, d_k = d_v = 64)
- Causal mask & autoregressive decoding
- Positional encoding (sine/cosine)
- Layer normalization + residual connections
- FlashAttention & attention visualization

## Files
- `index.html` — Full learning resource page (served at portal `/transformer-learning`)
- `transformer.html` — Compact summary page (served at portal `/transformer`)