# sk3 Talks & Presentations (`sk3-talks`)

Archived interactive conference presentations, speaker cue tools, slide artwork, and historical prototypes for **[sk3](https://github.com/octetta/sk3)** — split out from **[skred-web](https://github.com/octetta/skred-web)** so talks can stay pinned to a known-good WASM version (`WASM_VERSION.txt`) without bloating the live web studio.

## Live Archive

👉 **[https://octetta.github.io/sk3-talks/](https://octetta.github.io/sk3-talks/)**

- **Code BEAM**: [Slide Deck](https://octetta.github.io/sk3-talks/codebeam.html) · [Mobile Cues](https://octetta.github.io/sk3-talks/cues.html) · [Printable Cues](https://octetta.github.io/sk3-talks/print-cues.html)
- **ADC Tokyo**: [Stage Deck](https://octetta.github.io/sk3-talks/tokyo-adc-stage.html) · [Notes](https://octetta.github.io/sk3-talks/tokyo-adc-notes.html) · [Reveal Deck](https://octetta.github.io/sk3-talks/adc-reveal-slides.html)
- **Other**: [Beeps & Ports](https://octetta.github.io/sk3-talks/beeps_and_ports_presentation.html) · [Reveal WASM Integration](https://octetta.github.io/sk3-talks/reveal_js_wasm_integration.html)

## Local Development

```bash
./fetch-wasm.sh   # Pull pinned WASM release from octetta/sk3
./serve-wasm.sh   # Serve locally on http://localhost:8080
python3 verify-sync.py  # Verify Code BEAM triad sync
```

## License

MIT License — see [LICENSE](LICENSE).
