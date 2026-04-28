# 🪔 Anuvaad

**[→ Try it live](https://nakliTechie.github.io/Anuvaad)**

A browser-native English → Indic translator that runs entirely on your device. No server, no API keys, no data leaves your computer.

## What it does

Translates English to **11 Indic languages** using AI4Bharat's IndicTrans2 model (200M, distilled), exported to ONNX and run via [onnxruntime-web](https://onnxruntime.ai/docs/get-started/with-javascript.html). The model downloads once (~1.3 GB), is cached in your browser, and works offline from then on.

| Language | Native | Script |
|---|---|---|
| Hindi | हिन्दी | Devanagari |
| Bengali | বাংলা | Bangla |
| Tamil | தமிழ் | Tamil |
| Telugu | తెలుగు | Telugu |
| Marathi | मराठी | Devanagari |
| Gujarati | ગુજરાતી | Gujarati |
| Kannada | ಕನ್ನಡ | Kannada |
| Malayalam | മലയാളം | Malayalam |
| Punjabi | ਪੰਜਾਬੀ | Gurmukhi |
| Odia | ଓଡ଼ିଆ | Odia |
| Urdu | اُردُو | Perso-Arabic |

## How to run

```bash
python3 -m http.server 8080
# open http://localhost:8080/index.html
```

No build step. No backend. One HTML file (~50 KB of code; the model is fetched from Hugging Face on first load and cached after).

## Why would you need this?

- **Privacy.** When you paste a contract clause or a personal letter into Google Translate, that text travels to a third-party server. This tool keeps everything on your device — nothing is transmitted anywhere after the one-time model download.
- **Offline.** Once cached, works on a plane, in a remote area, anywhere without a connection.
- **No API costs or rate limits.** Translate a million sentences for free.
- **Sensitive environments.** Air-gapped systems, regulated industries (legal, medical, finance) where data cannot leave the network.
- **Auditability.** Every line of code is in this repo. No black box, no telemetry, no network calls beyond the one-time model fetch from Hugging Face.

## Tech

- **[IndicTrans2 200M](https://huggingface.co/ai4bharat/indictrans2-en-indic-dist-200M)** — AI4Bharat's distilled 22-language en→indic translation model, MIT-licensed.
- **[onnxruntime-web](https://onnxruntime.ai/docs/get-started/with-javascript.html)** — runs ONNX models in the browser via WebAssembly.
- **[`naklitechie/indictrans2-en-indic-dist-200M-ONNX`](https://huggingface.co/naklitechie/indictrans2-en-indic-dist-200M-ONNX)** — the ONNX bundle this app loads. Bit-exact equivalent to PyTorch on greedy decoding (528/528 fixtures).
- **JS port of `IndicTransToolkit.IndicProcessor`** — handles the script normalization (Devanagari ↔ Tamil/Bengali/etc.) and Moses-style tokenization. 100% parity with the upstream Python on 528 fixtures. Source at [`prashnam/prashnam-voice`](https://github.com/prashnam/prashnam-voice/tree/main/browser-prep/js).

Zero build tooling. One HTML file with all JS inlined.

## How the pipeline works

```
English text
    ↓ IndicProcessor.preprocess (Moses tokenize, mask URLs/numerals, prefix lang tags)
"eng_Latn hin_Deva The Prime Minister addressed the nation yesterday evening ."
    ↓ tokenizer_src.json (BPE)  →  input IDs
[4, 15, 18, …]
    ↓ encoder_model.onnx (onnxruntime-web)
encoder_hidden_states  [B, S, 512]
    ↓ greedy decode loop (decoder_model.onnx + decoder_with_past_model.onnx)
[2, 3947, 1825, …, 2]
    ↓ tokenizer_tgt.json
"प्रधानमंत्री ने कल शाम राष्ट्र को संबोधित किया ।"  (Devanagari-normalized, raw model output)
    ↓ IndicProcessor.postprocess (transliterate → native script + detokenize)
"प्रधानमंत्री ने कल शाम राष्ट्र को संबोधित किया।"
```

For non-Devanagari Indic languages (Tamil, Bengali, etc.), the model emits Devanagari and `IndicProcessor.postprocess` transliterates to the native script via per-script Unicode offset arithmetic.

## Licence

MIT. Preserves the upstream AI4Bharat IndicTrans2 licence terms.

## Citation

If you use this in research or production, please cite the original paper:

```bibtex
@article{ai4bharat-indictrans2,
  title   = {IndicTrans2: Towards High-Quality and Accessible Machine Translation Models for all 22 Scheduled Indian Languages},
  author  = {Gala, Jay and Chitale, Pranjal A. and others},
  journal = {Transactions on Machine Learning Research},
  year    = {2023}
}
```

---

Built by [Chirag Patnaik](https://github.com/NakliTechie) as part of the [prashnam](https://github.com/prashnam) language-tools series.
