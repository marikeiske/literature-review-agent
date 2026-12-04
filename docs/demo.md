# Demonstration guide

[Watch the application demonstration on YouTube](https://youtu.be/s5Ylcdz59hQ)

This is an illustrative walkthrough, not a recorded execution or measured benchmark.

## Run locally

Follow the [quick start](../README.md#quick-start-windows), configure a supported provider, and index legally obtained PDFs as described in [corpus/FONTES.md](../corpus/FONTES.md). Start the UI with `python app.py` and open http://127.0.0.1:8765.

## Evidence review workflow

1. Ask a question about a fact in the indexed corpus.
2. Inspect the answer's page-level citations and verifier status.
3. Open the cited PDF page and compare the claim with the evidence.
4. Approve, request correction or reject the answer. Only approval saves a note.
5. Inspect the execution trace and stop reason.

Try a question outside the corpus to observe refusal behavior. The deterministic verifier checks page access and numeric evidence, not semantic correctness; human review remains essential.

For automated UI demonstrations with synthetic PDFs, see the Playwright tests in `tests/ui` and the development instructions in the README.

Never publish API keys, private logs or copyrighted source PDFs in screenshots or recordings.
