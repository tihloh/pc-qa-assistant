# Screen assistant

Agent: chatgpt. Status: source implemented; Windows runtime unverified.

- 2026-11-27-screen-001 — Confirmed source: screen assistant supports local/remote Ollama and direct cloud, selectable monitor, OCR-only/hybrid/vision, response streaming, short token limit, saved settings, and live diagnostics. Audio remains independent. Source: PCSoundCapture/ScreenAssistantForm.cs, ScreenOcr.cs, AppSettings.cs, MainForm.cs; commit 0cac2791417550ea4bc04c387316014e721e67bd.
- 2026-11-27-screen-002 — Decision/source: OCR text changes are independent of pixel threshold across modes; duplicate normalized text is skipped, two matching changed readings or three consecutive differing observations confirm changes. Pixel changes in hybrid/vision use configurable threshold and stable frames; default 2%. OCR preview is local; text requests prioritize changed lines within 4000 characters. Sources: 5f4e5e79a87df326d7ffc1c707762c5ee18113db, 1b18137f297e503ea30274b736d56d6a13d1eaea, 0cd5865bff587a189dd2d6b4d808979474aa0ac3.
- 2026-11-27-screen-003 — Confirmed source: OCR-only sends text, not images; Tesseract English language data downloads once. Vision needs an image-capable model; text-only model recommended for OCR. Preserve consent, no permanent screen storage, and local/cloud selection.
- Open verification: test small text edits, pointer movement, OCR recognition, stable visual changes, streaming and cancellation on Windows. Measure actual latency; no speed guarantee. No unified audio/screen context or window/region capture implemented in the inspected source.
