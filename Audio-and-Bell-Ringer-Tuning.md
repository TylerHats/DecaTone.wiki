# Audio Normalization, DSP and Bell Ringer Tuning

This guide covers DecaTone's v1.4.0 hardware/browser audio pipeline, 5-slot conference mixing, vintage acoustic modeling, and mechanical bell resonance calibration.

---

## 1. Real-Time ESP32-S3 Audio Pipeline (Core 1)

### A. Continuous 32 kHz → 16 kHz ADC DMA Microphone Capture
- Handset electret microphones (`MAX4466` powered from `3V3` on `GPIO 1`) are sampled by **ESP-IDF v4.4 continuous ADC DMA** at **32,000 Hz** (satisfying ESP32-S3 `SOC_ADC_SAMPLE_FREQ_THRES_LOW = 20 kHz`) and decimated 2:1 via boxcar averaging `(s0 + s1) >> 1` into jitter-free **16 kHz** PCM (with automatic `analogRead` fallback if DMA initialization fails).
- **DC Blocker, Noise Gate & Outbound AGC**: Dynamically tracks idle bias (~2048), gates low-level ambient hum, and stabilizes speech amplitude before `[0x01]` AES-256-GCM encryption.

### B. 5-Slot Inbound Conference Mixer (`MAX_MIX_SLOTS = 5`: slot 0 plus 4 dynamic slots)
- Incoming encrypted `[0x01]` (1-to-1) and `[0x04][senderSlot]` (multi-party conference) streams are routed by `pushInboundSlotAudio(slot, pcm, count)` into independent per-slot lock-free SPSC ring buffers.
- **Per-Slot Dynamic RMS Leveling**: Each talker slot runs an independent -18 dBFS EMA leveler with soft-knee peak limiting before conference summation, so quiet callers aren't drowned out by louder participants.
- **Real-Time Sidetone & Local Bell Tone Synth**: Mixes adjustable sidetone (`0%–30%`) and 12 crystal-accurate local Bell progress tones (`dial`, `stutter_dial`, `dnd_dial`, `stutter_dnd`, `ringback`, `busy`, `reorder`, `call_waiting`, `beep`, `chirp`, `whisper_dial`, `howler`).

### C. Browser WebPhone `AudioWorklet` Pipeline
- The browser Softphone (`WebAudioSoftphone`) uses `/audio/playback-worklet.js` for off-main-thread 16 kHz capture, per-slot multi-party conference mixing, chunked `[0x03]` voicemail streaming, and identical carbon-mic warmth DSP profiles (`vintage_pots`, `early_1930s`, `modern_hd`).

---

## 2. Vintage Acoustic Profiles

Select per handset or web softphone under **Phone Settings → Audio DSP Profile**:
1. **Vintage POTS (Default)**: 300 Hz – 3400 Hz bandpass with gentle non-linear carbon-granule warmth.
2. **1930s Early Bell System**: Narrower 450 Hz – 2500 Hz bandpass with stronger antique compression.
3. **Modern HD**: Full uncolored 16 kHz wideband linear PCM.

---

## 3. DRV8871 H-Bridge Bell Tuning & Acoustic Resonance Sweep

### A. Frequency Calibration
Polarized mechanical ringers resonate sharply at a physical frequency (`16.6 Hz – 50 Hz`, e.g. `20.0 Hz` for Western Electric C4A, `20–25 Hz` for AE, or `16.6 / 25 / 30 / 33.3 Hz` for harmonic ringers).
- Run **Phone Settings → Resonance Sweep** (`calibration_step` / `calibration_stop`) while holding the handset near the brass gongs to sweep `15 Hz – 35 Hz` via real MAX4466 RMS microphone measurements and lock onto your ringer's acoustic peak.

### B. Supported Ring Cadences
- **`traditional`**: Standard North American `2000,4000` (2s ON / 4s OFF).
- **`double_ring`**: British / European style `800,400,800,4000`.
- **`short_short_long`**: `400,200,400,200,1200,3600`.
- **`continuous`**: Steady bell activation during ring interval.
- **Custom Cadence & Per-Friend Ring Styles**: Define comma-separated millisecond on/off lists globally or per accepted friend (plus VIP status).
