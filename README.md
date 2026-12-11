# CodeBot AI

A static, browser-based AI workspace.

## Features
- Local AI chat and coding help using WebLLM + Qwen2.5 0.5B
- Website starter generation with isolated preview and HTML download
- PDF text extraction with PDF.js
- Image preview and OCR with Tesseract.js
- Browser speech recognition and speech synthesis

Visitors should click **Load AI model** to download and initialize the local model; the page does not download it automatically on arrival.

## Run locally
Serve this folder over localhost (for example, VS Code Live Server). Open `index.html` in a current WebGPU-capable Chrome/Edge browser.

## Publish
Create a **public** GitHub repository named `CodeBot`, upload `index.html` (and this README if desired) to the repository root, then open Settings > Pages. Choose **Deploy from a branch**, select `main` and `/(root)`, then Save.

## Important limitations
- The local text model downloads on first use (about 945 MB estimated GPU memory); performance and availability depend on the visitor's device and browser.
- PDF extraction works for selectable text, not scanned-image OCR.
- Image Lab provides preview + OCR; full visual scene understanding needs a multimodal vision model and a secure backend.
- Voice features depend on browser support and microphone permission.
- This static site has no user accounts, cloud chat sync, or shared unlimited cloud AI.
- Never place private API keys in this public repository.
