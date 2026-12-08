<div align="center">
  <img src="./assets/signal-flow.svg" width="820" alt="" />
  <h1>Grigorii Danilin</h1>
  <p><strong>Junior ML / AI Engineer</strong> · Paris, France</p>
  <p>Local-first ML · Multimodal systems · On-device inference</p>
  <p>
    <a href="https://nefelim584.github.io/Resume/"><strong>Résumé</strong></a>
    &nbsp;·&nbsp;
    <a href="https://huggingface.co/Nefelim584">Hugging Face</a>
    &nbsp;·&nbsp;
    <a href="https://www.kaggle.com/mrgrin548">Kaggle</a>
    &nbsp;·&nbsp;
    <a href="mailto:mr.grin584@gmail.com">Email</a>
  </p>
</div>

## What I build

I build tools that run ML on the hardware people already have. In **Photo-to-3D Studio**, a vision-language model extracts structured parameters from reference photos, and a deterministic compiler turns them into editable Blender scenes and GLB assets. I measure how closely the renders match the references with per-view silhouette IoU.

## Selected open-source projects

### [MeetSummary ↗](https://github.com/Nefelim584/MeetSummary)
`Swift` · `macOS` · `On-device speech`

A macOS meeting recorder that captures microphone and system audio on separate tracks. On-device transcription, speaker diarization, and summarization turn recordings into Markdown notes with decisions and action items.

### [Heretic for macOS ↗](https://github.com/Nefelim584/heretic-macos)
`Python` · `PyTorch MPS` · `Apple Silicon`

An Apple Silicon port of Heretic. The backend uses Metal for local GPU acceleration and exposes a configurable working-set limit for unified memory.

### [OOM-Guard ↗](https://github.com/Nefelim584/OOM-Guard)
`Python` · `MCP` · `Local coding models`

An MCP server that gives coding agents symbol-level views of Python code. It can return signatures, call relationships, or source bodies under a per-session token budget.

### [Daily Digest ↗](https://github.com/Nefelim584/Daily_digest)
`Rust` · `Axum` · `TextRank`

A Rust pipeline for AI and tech news. It groups related articles with TF-IDF and produces extractive summaries without a cloud LLM.

## Toolkit

**ML & NLP** — Python, PyTorch, Hugging Face Transformers, vision-language models  
**On-device inference** — PyTorch MPS, llama.cpp, speech recognition and speaker diarization  
**Systems & tooling** — Rust, Swift, Axum, Docker, pytest
