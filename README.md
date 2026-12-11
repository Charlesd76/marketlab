# MarketLab1 — v0.8 development preview

A local-first fictional financial-market simulator and AI evaluation environment, directed by Charles Doolin with AI-assisted development. This is a research prototype, not financial advice or a live trading system.

**Publication status:** The development preview is available as a downloadable ZIP archive.

[Download MarketLab1 v0.8](https://github.com/Charlesd76/marketlab/blob/main/MarketLab1_v0.8_Development_Preview.zip?raw=true)

## Demonstrated on Windows

- Market interface, owner authentication, fictional portfolio and local Gemma interaction.
- Token counts, inference duration, response logging and market state preservation during observed requests.
- Qwen selection and graceful handling of a failed model request; successful Qwen inference inside MarketLab is not yet verified.

## Known limitations

- Gemma produced inconsistent monetary figures and recommendations outside the fictional stock universe. Root causes are not established.
- Response latency and context limits need investigation; long answers may be truncated.
- Conversation area is small; fullscreen clipping remains unresolved.
- Security and session isolation are not comprehensively validated. Keep the server on loopback; do not expose it to the internet.
- The assembled preview has not been independently tested end-to-end on a fresh Windows installation.

## Running the preview

Download and extract the ZIP before running the application. Python 3.11, Flask, and a local Ollama installation are required. Install requirements, pull `gemma3:4b` or `qwen3.5:4b`, and run `python launch_marketlab_008.py`. Open `http://127.0.0.1:8766`. Keep the owner access token private. Stop the server with Ctrl+C.

This project is under active development. Its purpose is to investigate model behavior and document failures, not to guarantee model accuracy.
