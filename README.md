<div align="center">
  <img src="./assets/signal-flow.svg" width="820" alt="" />
  <h1>Grigorii Danilin</h1>
  <p><strong>Junior ML / AI Engineer</strong> · Paris, France</p>
  <p>Local-first ML · Multimodal systems · On-device inference</p>
  <p>
    <a href="https://nefelim584.github.io/Resume/"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-FFD37A?style=for-the-badge&amp;logo=readme&amp;logoColor=17203B" alt="Résumé" /></a>&nbsp;<a href="https://huggingface.co/Nefelim584"><img src="https://img.shields.io/badge/Hugging%20Face-BCA6FF?style=for-the-badge&amp;logo=huggingface&amp;logoColor=17203B" alt="Hugging Face" /></a>
    <a href="https://www.kaggle.com/mrgrin548"><img src="https://img.shields.io/badge/Kaggle-6CE0FF?style=for-the-badge&amp;logo=kaggle&amp;logoColor=17203B" alt="Kaggle" /></a>&nbsp;<a href="mailto:mr.grin584@gmail.com"><img src="https://img.shields.io/badge/Email-6AE7D2?style=for-the-badge&amp;logo=gmail&amp;logoColor=17203B" alt="Email" /></a>
  </p>
  <p>
    <a href="https://github.com/Nefelim584?tab=followers"><img src="https://img.shields.io/github/followers/Nefelim584?style=flat-square&amp;label=Followers&amp;labelColor=18233F&amp;color=BCA6FF" alt="GitHub followers" /></a>
    <a href="https://github.com/Nefelim584?tab=repositories"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2FNefelim584&amp;query=%24.public_repos&amp;style=flat-square&amp;label=Public%20repos&amp;labelColor=18233F&amp;color=6AE7D2" alt="Public repositories" /></a>
  </p>
</div>

## What I build

I build tools that run ML on the hardware people already have. In **Photo-to-3D Studio**, a vision-language model extracts structured parameters from reference photos, and a deterministic compiler turns them into editable Blender scenes and GLB assets. I measure how closely the renders match the references with per-view silhouette IoU.

## Selected open-source projects

### MeetSummary

[![MeetSummary repository](https://img.shields.io/badge/Source%20code-18233F?style=flat-square&logo=github)](https://github.com/Nefelim584/MeetSummary) [![MeetSummary latest release](https://img.shields.io/github/v/release/Nefelim584/MeetSummary?style=flat-square&labelColor=18233F&color=6AE7D2)](https://github.com/Nefelim584/MeetSummary/releases/latest)

`Swift` · `macOS` · `On-device speech`

A macOS meeting recorder that captures microphone and system audio on separate tracks. On-device transcription, speaker diarization, and summarization turn recordings into Markdown notes with decisions and action items.

### Heretic for macOS

[![Heretic for macOS repository](https://img.shields.io/badge/Source%20code-18233F?style=flat-square&logo=github)](https://github.com/Nefelim584/heretic-macos) [![Heretic for macOS license](https://img.shields.io/github/license/Nefelim584/heretic-macos?style=flat-square&labelColor=18233F&color=BCA6FF)](https://github.com/Nefelim584/heretic-macos/blob/HEAD/LICENSE)

`Python` · `PyTorch MPS` · `Apple Silicon`

An Apple Silicon port of Heretic. The backend uses Metal for local GPU acceleration and exposes a configurable working-set limit for unified memory.

### OOM-Guard

[![OOM-Guard repository](https://img.shields.io/badge/Source%20code-18233F?style=flat-square&logo=github)](https://github.com/Nefelim584/OOM-Guard) [![OOM-Guard license](https://img.shields.io/github/license/Nefelim584/OOM-Guard?style=flat-square&labelColor=18233F&color=6CE0FF)](https://github.com/Nefelim584/OOM-Guard/blob/HEAD/LICENSE)

`Python` · `MCP` · `Local coding models`

An MCP server that gives coding agents symbol-level views of Python code. It can return signatures, call relationships, or source bodies under a per-session token budget.

### Daily Digest

[![Daily Digest repository](https://img.shields.io/badge/Source%20code-18233F?style=flat-square&logo=github)](https://github.com/Nefelim584/Daily_digest) [![Daily Digest latest release](https://img.shields.io/github/v/release/Nefelim584/Daily_digest?style=flat-square&labelColor=18233F&color=FFD37A)](https://github.com/Nefelim584/Daily_digest/releases/latest)

`Rust` · `Axum` · `TextRank`

A Rust pipeline for AI and tech news. It groups related articles with TF-IDF and produces extractive summaries without a cloud LLM.

## GitHub stats

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Nefelim584&amp;theme=tokyonight" width="340" alt="GitHub activity: stars, commits, pull requests, and issues" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Nefelim584&amp;theme=tokyonight" width="340" alt="Most-used languages by repository" />
</div>

## Toolkit

**ML & NLP** — Python, PyTorch, Hugging Face Transformers, vision-language models  
**On-device inference** — PyTorch MPS, llama.cpp, speech recognition and speaker diarization  
**Systems & tooling** — Rust, Swift, Axum, Docker, pytest
