# ⚖️ Aletheia | Deep Learning Truth Engine

Aletheia is a lightweight, browser-based Semantic Truth Verification engine. It audits Large Language Model (LLM) outputs for hallucinations by mathematically verifying AI-generated text against a ground-truth source document. 

## 🚀 Live Demo
[Launch Aletheia](https://arshansiddiqui347.github.io/aletheia/)

*(Note: The AI model is ~23MB and downloads once on first use. Subsequent audits run instantly on-device.)*

## 🧠 The Engineering: Why is this hard?
Standard embedding models (like simple cosine similarity) are easily fooled by subtle context changes. For example, an AI can flip the meaning of a sentence by adding the word "**not**", or by swapping "**profit**" with "**loss**". Standard AI models will give these lies a 98% similarity score.

Aletheia solves this with a **three-tier defense architecture**:

### 1. Deep Learning Embeddings (`Transformers.js`)
We run the `all-MiniLM-L6-v2` Neural Network directly in the user's browser. This converts sentences into 384-dimensional mathematical vectors, allowing us to calculate the semantic distance between the AI's claim and the source document without sending data to a server.

### 2. Regex Negation Checker
To catch the "Quantum Negation" flaw (where AI removes a "not"), Aletheia implements a word-boundary Regex engine (`\b`). If the source says "cannot be described" and the AI says "can be described", the engine flags a contradiction regardless of how high the AI similarity score is.

### 3. Antonym Dictionary
A custom dictionary of opposing financial and logical terms (e.g., *profit/loss*, *gain/drop*, *increase/decrease*). If the AI flips a negative fact into a positive one, the engine catches the semantic inversion.

## 🔒 Browser Security & URL Fetching
Aletheia includes a "Fetch from URL" feature. However, due to strict **CORS (Cross-Origin Resource Sharing)** policies enforced by modern browsers, directly scraping websites from a client-side application is blocked for security reasons. 
*   Aletheia uses a public CORS proxy to attempt extraction.
*   If a website's security headers block the proxy, the system gracefully degrades and prompts the user to paste the text manually. This ensures 100% reliability and zero server-side scraping costs.

## 🛠️ Tech Stack
- **Machine Learning:** `@huggingface/transformers` (Transformers.js) for in-browser NLP.
- **Logic Engine:** Vanilla JavaScript (Regex, Cosine Similarity, Dictionary mapping).
- **Frontend:** HTML5 / CSS3 (Dark mode SaaS dashboard).
- **Deployment:** GitHub Pages (100% client-side, no backend required).

## 📊 Test Cases Passed
| Test Case | Type of Lie | How Aletheia Catches It |
| :--- | :--- | :--- |
| **The Quantum Negation** | Missing "not" | Regex Negation Checker (Overrides 0.985 Sim Score) |
| **The Corporate Spin** | Profit vs Loss | Antonym Dictionary (Overrides 0.839 Sim Score) |
| **The Martian WiFi** | Total Fabrication | Low Deep Learning Embedding Similarity (< 0.55) |
