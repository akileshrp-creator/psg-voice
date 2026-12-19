Pinned copies of open-source files used by the Atlas mic window and the PSG Gallery.
Kept here so an outside update can never change what runs on our site.

- ort/: onnxruntime-web 1.31.1 (MIT), runs the speech-detection model
- silero_vad_v5.onnx: Silero VAD v5 (MIT), from @ricky0123/vad-web 0.0.31 (ISC)
- kokoro/kokoro.web.js: kokoro-js 1.2.1 (Apache-2.0), Atlas's optional voice
- tjs/: onnxruntime files that match Transformers.js 3.5.1 (Apache-2.0), used by kokoro-js
The voice model itself (Kokoro-82M, Apache-2.0) downloads once from Hugging Face and is cached by the browser.
