# AI voice models (Smart Key App)

Smart Key Android App ke **Offline AI** ke liye models. App inhe sirf **ek baar** download karti hai, isliye har App update chhota rehta hai.

| File | Kya hai |
|---|---|
| `silero_vad.onnx` | VAD: awaaz kab shuru/khatam hui |
| `stt.zip` | Sunna (awaaz → text): Shruti Moonshine Hindi (sherpa-onnx) |
| `tts.zip` | Bolna (text → awaaz): Kokoro int8 multi-lang, Hindi voice |
| `manifest.json` | Har file ka size aur sha256 |

Release: **v1** (Actions > "Build models release" se banti hai).

⚠️ App tabhi download kar paayegi jab ye repo **Public** ho (Settings → General → Danger Zone → Change visibility → Public). Isme sirf open-source models hain, koi personal data nahi.

Models ke licence: sherpa-onnx (Apache-2.0), Kokoro (Apache-2.0), Silero VAD (MIT), Shruti (dekho `stt.zip` ke andar NOTICE).
