# Aletheia | Semantic Truth Verification Engine

Aletheia is a lightweight, browser-based command-line tool designed to audit Large Language Model (LLM) outputs for hallucinations. It mathematically verifies AI-generated text against a ground-truth source document to detect fabricated facts.

## 🚀 Live Demo
[Launch Aletheia Terminal](https://arshansiddiqui347.github.io/aletheia/)

## 🧠 The Engineering
Most RAG (Retrieval-Augmented Generation) applications blindly trust the LLM. Aletheia audits the output using a custom NLP pipeline built entirely in pure JavaScript:

1. **Tokenization:** Text is sanitized and split into individual word tokens.
2. **TF-IDF Vectorization:** Sentences are converted into multi-dimensional mathematical vectors using Term Frequency-Inverse Document Frequency (TF-IDF).
3. **Cosine Similarity:** We calculate the angle between the AI's sentence vector and the source document's sentence vectors. If the similarity score drops below the threshold (0.35), the sentence is flagged as a hallucination.

## 💻 Usage
Once the terminal loads, use the following commands:
- `load "source text here"` - Loads the ground-truth document.
- `audit "ai generated text here"` - Runs the vector math audit.
- `status` - Checks the current loaded document.

## 🛠️ Tech Stack
- **Vanilla JavaScript** (No external NLP libraries; pure mathematical implementation).
- **CSS3** (CRT monitor scanline effects, custom terminal styling).
- **GitHub Pages** (Hosting).
