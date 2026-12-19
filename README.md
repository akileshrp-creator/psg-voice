# psg-voice

A small "Speak to Atlas" window for the PSG Gallery assistant (Atlas).

Pages inside Google Sites and Google Apps Script are not allowed to use the microphone, so the mic button in Atlas
opens this page in a small window. It turns speech into text with the browser's own speech recognition (Chrome or
Edge; English (India), Hindi or Tamil), lets the person correct the text, and sends it back to the Atlas window that
opened it. Text is sent only to a Google Apps Script page. The page stores nothing and holds no keys or data.
