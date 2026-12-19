# psg-voice

The small "Atlas is listening" window used by the PSG Gallery assistant (Atlas) at Sharpsell.

Pages inside Google Sites and Google Apps Script are not allowed to use the microphone, so the mic button in Atlas
opens this page in its own window. It sends what it hears back only to the Atlas page that opened it, and keeps nothing.

## How it listens

- **Any language (default).** The voice is recorded here as 16 kHz WAV and handed to Atlas. Atlas's server sends it to
  Gemini 3.5 Transcribe, which detects the language on its own and follows a speaker who mixes languages in one
  sentence (Hindi or Tamil with English, for example). Client and product names are passed to it as a word list so they
  are spelt right. The words are then put into English for Atlas's search, and the person sees both.
- **One chosen language.** The browser's own speech recognition (Chrome, Edge) writes the words live so they can be
  corrected before sending. If the browser cannot do that language, the page switches to the first way for it.

Languages offered: English (India), Hindi, Bengali, Marathi, Telugu, Tamil, Gujarati, Urdu, Kannada, Odia, Malayalam,
Punjabi, Assamese, plus "Any language".

## Why this approach (checked 19 Dec 2026)

| Option | Indian languages | Where it runs | Verdict |
| --- | --- | --- | --- |
| Gemini 3.5 Transcribe | 85+ languages, auto detection, code mixing | Google, through Atlas's server (key stays there) | Used for "Any language" |
| Browser Web Speech API | Many `-IN` locales in Chrome | Google's speech service via the browser | Used for live text in a chosen language |
| AI4Bharat IndicConformer 600M | All 22 scheduled languages | Needs a server with NeMo or ONNX | Best open model, but no server to host it |
| Swanada (in-browser) | 10 Indic languages plus Indian English | In the browser, large download | Too heavy for a small pop-up |
| Whisper in the browser (Transformers.js) | Weak on Indian languages | In the browser | Not accurate enough |

Spoken test sentences in Hindi, Hindi-English mix, Tamil, Telugu, Marathi and Bengali were written down
correctly by Gemini 3.5 Transcribe in about 1.2 to 1.9 seconds each (a Malayalam one kept the names but changed the last word). The general Gemini model misheard names
("Hero MotoCorp" as "Hiromoto Carp"), so it is only a fallback.
