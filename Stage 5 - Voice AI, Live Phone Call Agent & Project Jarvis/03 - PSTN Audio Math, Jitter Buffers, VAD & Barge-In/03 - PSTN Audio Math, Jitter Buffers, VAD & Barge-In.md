# Element 5.3 — PSTN Audio Math, Jitter Buffers, VAD & Barge-In (<800ms)

> **Core Question:** *Why does a voice agent sound robotic when latency hits 1.8 seconds—and what exact audio math happens every 20 milliseconds on a phone call?*

---

## 1. Under the Hood: PSTN Audio Wire Math
- Standard phone lines (PSTN) transmit **8kHz G.711 μ-law mono** audio—that is **160 bytes per 20ms packet**!
- Modern neural VAD (**Silero VAD**) and streaming STT (**Deepgram**) expect **16kHz linear PCM** (16-bit signed integers)—so your transport must resample cleanly (`8kHz μ-law ↔ 16kHz/24kHz PCM`) without clipping or pitch distortion.
- **Jitter Buffers & AEC:** Mobile networks deliver packets unevenly (jitter), requiring tiny smoothing buffers; speakerphones feed TTS output back into the mic, requiring **Acoustic Echo Cancellation (AEC)** with a playback reference stream.

---

## 2. The <800ms Latency Budget & Turn Detection
| Stage | Target Budget |
| :--- | :--- |
| PSTN / Network Transport | ~80 ms |
| Silero VAD + Semantic End-of-Turn | ~150 ms |
| Streaming STT (`Deepgram Nova`) | ~150 ms |
| Fast LLM TTFT (`Gemini Flash` / `GPT-4o-mini` / `Groq`) | ~250 ms |
| Streaming TTS TTFB (`Cartesia Sonic`) | ~90 ms |
| **Total Turn-Around** | **~720 ms** |

- **Semantic Turn Detection:** Pure silence timers cut callers off mid-sentence (*"I want to book for..."* [0.5s pause]). Semantic turn models inspect partial text to tell whether a thought is unfinished.
- **Barge-In:** The instant Silero VAD detects user speech while TTS is playing, cancel the Cartesia/ElevenLabs stream and flush the Twilio/WebRTC outbound audio queue immediately.

---

## 3. Watch, Read & Do
- **Watch:** DeepLearning.AI *Building AI Voice Agents for Production* lessons on *Turn Detection, VAD & Barge-in*.
- **Read:** LiveKit / Pipecat docs on *Silero VAD (`min_silence_duration`, `min_volume`), Krisp Noise Cancellation & Telephony Audio Codecs*.
- **Do:** Log timestamps (`vad_end → stt_final → llm_ttft → tts_first_byte`) on a real call and compare `stop_secs=0.2` vs. `0.7` on a noisy connection.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
