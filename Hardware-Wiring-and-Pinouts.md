# Hardware Wiring and Pinouts

This page documents the complete hardware architecture, pinout assignments, and electrical interface circuits for converting a vintage rotary telephone (Western Electric 500/2500/302, Automatic Electric, British GPO 706/746, Kellogg, or similar) into an End-to-End Encrypted DecaTone terminal using a **Hosyond ESP32-S3-WROOM-1** (8MB Octal PSRAM / 16MB Flash).

> [!CAUTION]
> **Emergency Services (E911 / 999 / 112) Notice:** A vintage rotary telephone modified with DecaTone operates exclusively over your private IP switchboard. It is **NOT** connected to the PSTN and **CANNOT** place emergency calls (`911`, `999`, `112`), especially during power, Wi-Fi, or server outages. Always keep a cellular or PSTN telephone accessible for emergencies.

---

## 1. Complete Pinout Table

| GPIO Pin | Function | Peripheral / Connection | Electrical Characteristics |
| :--- | :--- | :--- | :--- |
| **GPIO 1** | ADC1_CH0 (DMA) | **MAX4466** Electret Microphone Analog Out | 0.0V – 3.3V Analog (`VCC = 3V3`); sampled continuously by ESP-IDF ADC DMA at 32 kHz & 2:1 boxcar decimated to 16 kHz |
| **GPIO 4** | Input Pullup | **Handset Hook Switch** | Grounded (`LOW`) when handset lifted; Open (`HIGH`) on cradle (30ms stable-state debounce) |
| **GPIO 5** | Input Pullup | **Rotary Dial Pulse Switch** | Normally Closed (`LOW`); opens/closes 1–10 times as dial returns (IRAM ISR via `esp_timer_get_time()` + `gpio_get_level()`) |
| **GPIO 6** | Input Pullup | **Rotary Dial Off-Normal Shunt** | Grounded (`LOW`) continuously while finger wheel is off its rest stop |
| **GPIO 7** | Digital Out | **DRV8871 H-Bridge `IN1`** | AC bell phase A (`16.6 Hz – 50 Hz`, `LOW` when idle for zero coil current) |
| **GPIO 15** | Digital Out | **DRV8871 H-Bridge `IN2`** | AC bell phase B (180° inverted from `IN1`, `LOW` when idle) |
| **GPIO 16** | I2S Output | **MAX98357A I2S `BCLK`** | I2S Bit Clock (16 kHz × 16-bit × 2 = 512 kHz) |
| **GPIO 17** | I2S Output | **MAX98357A I2S `LRCK`** | I2S Word Select / Frame Clock (16 kHz) |
| **GPIO 18** | I2S Output | **MAX98357A I2S `DOUT`** | I2S Serial Audio Data Stream Out |
| **GPIO 48** | Output | **WS2812 RGB Status LED** | Onboard multi-color status indicator |
| **GPIO 0** | Input Pullup | **Boot / Reset Button** | Hold continuously for **5 seconds** at runtime/boot for Factory Reset & Setup AP |

---

## 2. Mechanical Bell Ringer — 3.3V Logic-Level DRV8871 H-Bridge AC Driver

> [!IMPORTANT]
> **Why an H-Bridge Is Required (Do NOT Use a Single IRF640N):**
> 1. Polarized twin-gong telephone ringers (Western Electric C4A, GPO 706/746, Kellogg harmonic ringers) use a **permanent-magnet biased armature** requiring true **bipolar current reversal** so the clapper swings cleanly to both gongs.
> 2. A standard `IRF640N` MOSFET needs $V_{GS} = 10\text{V}$ and will not saturate cleanly from 3.3V ESP32-S3 GPIO pins.
>
> Using a **DRV8871** H-bridge driver (`6.5V–45V`, `3.6A` max, native 3.3V CMOS inputs, internal dead-time and flyback diodes) on **GPIO 7 (`IN1`)** and **GPIO 15 (`IN2`)** produces a clean **56V–88V peak-to-peak bipolar AC waveform** from a compact 28V–44V DC boost supply.

```text
                      +28V to +42V DC (From MT3608 / XL6009 / HV Boost Module)
                                   |
                                   v
                        +---------------------+
                        |       VM / V+       |
ESP32-S3 GPIO 7  ------>| IN1            OUT1 |-------+----[ 0.47uF - 1.0uF 250V ]----+
   (10k to GND)         |                     |       |    (Polypropylene Film Cap)   |
                        |   DRV8871 H-Bridge  |       |                               v
ESP32-S3 GPIO 15 ------>| IN2   Driver IC     |       |                       +---------------+
   (10k to GND)         |                     |       |                       | Polarized     |
                        | ILIM           OUT2 |-------------------------------| Dual-Gong     |
                        |  |             GND  |                               | Ringer Coils  |
                        +--+--------------+---+                               | (1kΩ - 4kΩ)   |
                           |              |                                   +---------------+
                        [68kΩ]            |
                           |              |
                           +--------------+---> Common GND
```

- **Idle Coasting**: Both `GPIO 7` and `GPIO 15` stay `LOW` when idle, keeping the DRV8871 in Hi-Z coast mode with **0 mA** steady coil draw.
- **Series Film Capacitor (`0.47µF – 1.0µF`, ≥250V Polypropylene)**: Preserves central-office AC resonance and blocks DC coil current. (You can reuse the vintage `0.47µF` Western Electric capacitor or fit a modern MKP film cap.)
- **Break-Before-Make Firmware Timing**: `BellRinger` alternates `(IN1=HIGH, IN2=LOW)` and `(IN1=LOW, IN2=HIGH)` cleanly every half-cycle across `16.6 Hz – 50 Hz`.

---

## 3. Handset Audio Connections

### A. Earpiece Speaker Output (MAX98357A I2S DAC / Class-D Amp)
- **VIN**: 5V regulated (`5V0` / `VBUS`)
- **GND**: Common GND
- **BCLK**: **GPIO 16**
- **LRC**: **GPIO 17**
- **DIN**: **GPIO 18**
- **SPK+ / SPK-**: Handset dynamic earpiece capsule (`8Ω–150Ω`, e.g., Western Electric U1/HA1)

### B. Microphone Input (MAX4466 Electret Pre-Amplifier)
- **VCC**: **3V3** (critical — do NOT power from 5V, so `VCC/2 = 1.65V` matches mid-scale of ESP32-S3 12-bit `ADC1_CH0`)
- **GND**: Common GND
- **OUT**: **GPIO 1 (`ADC1_CH0`)** captured continuously at **32 kHz ADC DMA** and decimated 2:1 to 16 kHz PCM
- **Gain Trimmer**: Set onboard trimmer to roughly 50%–70%

---

## 4. Rotary Dial & Hook Switch Wiring

- **Hook Switch (`GPIO 4` ↔ `GND`)**: Grounded (`LOW`) when the handset is lifted off the cradle (`INPUT_PULLUP`).
- **Rotary Dial Pulse Switch (`GPIO 5` ↔ `GND`)**: Pulses open/closed as the governor spins the dial back (`1`–`10` pulses; `10` = digit `'0'`).
- **Rotary Dial Off-Normal Shunt (`GPIO 6` ↔ `GND`)**: Closed while the wheel is turned away from rest, rejecting cradle/cord contact bounce.

For complete schematics including discrete MOSFET alternatives, see [docs/schematics/schematic_diagrams.md](https://github.com/TylerHats/DecaTone/blob/main/docs/schematics/schematic_diagrams.md).
