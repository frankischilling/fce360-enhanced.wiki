# Audio Functions

The FCE360 Enhanced audio API lets Lua scripts observe the mixed output that players hear, inspect individual APU channels, run spectral analysis, and even apply real-time filters to the audible signal. This page reorganises the functions by task and explains how they fit together so you can pick the right tool for metering, visualisation, or audio-driven gameplay logic.

---

## 1. Mixed Output Access
Use these helpers when you want to look at the *final* audio stream after all NES channels have been mixed together.

### `getaudioenabled()`
**Purpose:** Quickly check whether audio is currently being generated.

- **Returns:** `boolean` — `true` while sound is enabled, `false` if the user muted audio or no ROM is active.
- **Why it matters:** Skip audio-dependent logic when sound is off so you do not run timers or drawings unnecessarily.

```lua
if not getaudioenabled() then
    drawtext(8, 8, "Audio disabled", 0x16)
    return
end
```

### `getaudiosample([index])`
**Purpose:** Read a single signed sample from the mixed output buffer.

- **Parameters:**
  - `index` *(optional)* — which sample to read. `0` is the oldest, `-1` (or no argument) is the most recent, negative values count from the end.
- **Returns:** `integer` — 32-bit signed sample. Value is `0` if audio is disabled or the buffer is empty.
- **Notes:** NES audio normally sits inside the ±32767 range, but expansion chips and filters can push beyond it.

```lua
local newest = getaudiosample()      -- last sample
local oldest = getaudiosample(0)     -- first sample still buffered
local recent = getaudiosample(-4)    -- fifth-most recent sample
```

### `getaudiobuffer([count])`
**Purpose:** Fetch multiple mixed samples at once.

- **Parameters:** `count` *(optional)* — how many samples to return (up to 256). Omit to receive the entire buffer.
- **Returns:** `table` — 1-indexed array of integers ordered oldest→newest. Empty table when audio is disabled.
- **Typical uses:** oscilloscopes, waveform drawing, batch statistics.

```lua
local samples = getaudiobuffer(64)
for i, value in ipairs(samples) do
    -- plot waveform here
end
```

### `getaudiosampleleft()` & `getaudiosampleright()`
**Purpose:** Access the left or right channel of the mixed stream.

- NES audio is mono today, so both functions return the same value. They exist for API symmetry and future stereo work.

---

## 2. Per-Channel Inspection
The NES APU has five channels (Pulse1, Pulse2, Triangle, Noise, DMC). These helpers let you introspect them individually.

### `getaudiochannel(channel)`
**Purpose:** Read the live register snapshot for one APU channel.

- **Parameters:** `channel` — `0=PULSE1`, `1=PULSE2`, `2=TRIANGLE`, `3=NOISE`, `4=DMC`.
- **Returns:** table with channel-specific fields (name, enabled state, duty/volume/period, DMC sample info, etc.).
- **Uses:** Build channel monitors, show which instruments are active, log register changes while reverse-engineering music engines.

```lua
local pulse1 = getaudiochannel(0)
if pulse1.enabled then
    drawtext(8, 8, string.format("Pulse1 period %d", pulse1.period), 0x27)
end
```

### `getaudiochannelsample(channel)`
**Purpose:** Grab the most recent sample *before* it was added to the mixed output.

- **Returns:** `integer` — `0` when the channel is muted or idle.
- **Why it is handy:** Compare an individual voice with the combined mix or drive channel-specific visuals.

```lua
local pulseSample = getaudiochannelsample(0)
local triSample   = getaudiochannelsample(2)
```

---

## 3. Frequency Analysis
FFT helpers reveal which frequencies are present. One works on individual channels (60 Hz history), the other on the final mix (full sample rate).

### `getaudiochannelfft(channel, [size])`
**Purpose:** Run a Fast Fourier Transform on a channel’s 60 Hz envelope history.

- **Parameters:**
  - `channel` — same numbering as above.
  - `size` *(optional, default 256)* — FFT length. Must be a power of two between 32 and 512.
- **Returns:** table containing:
  - `magnitude` / `phase` arrays (length `size/2 + 1`)
  - `size`, `sampleRate` (always 60 Hz), `frequencyResolution`
  - `channel`
- **Good to know:** Because samples are collected once per frame, you get envelope/amplitude spectra, not raw audio waveforms.

```lua
local fft = getaudiochannelfft(0, 256)
if fft.magnitude then
    local peakMag, peakBin = 0, 1
    for bin, mag in ipairs(fft.magnitude) do
        if mag > peakMag then peakMag, peakBin = mag, bin end
    end
    local peakHz = (peakBin - 1) * fft.frequencyResolution
    drawtext(8, 8, string.format("Pulse1 peak %.2f Hz", peakHz), 0x27)
end
```

### `getaudiofft([size])`
**Purpose:** FFT of the *mixed* output at the emulator’s full playback sample rate.

- **Parameters:** `size` *(optional, default 256)* — power of two in the 32–512 range.
- **Returns:** same fields as the channel FFT, but `sampleRate` matches the output device (e.g., 44100 Hz).
- **Use cases:** real spectrum analysers or visualisers reacting to the audible signal.

---

## 4. Filtering the Output
Two filters share the same parameter vocabulary. One is for analysis only, the other modifies the sound users hear.

### `getaudiofiltered([filterType], [cutoff], [q], [filterId])`
**Purpose:** Apply a biquad filter to the *current sample* purely for analysis.

- **Parameters:**
  - `filterType` *(default "lowpass")* — accepts `"lowpass"`, `"highpass"`, `"bandpass"`, `"notch"` (aliases `lp`, `hp`, `bp`, `bs`).
  - `cutoff` *(default 1000.0)* — Hz.
  - `q` *(default 0.707)* — controls how sharp the filter is.
  - `filterId` *(default 0)* — choose 0–9 to maintain separate filter states in parallel.
- **Returns:** filtered sample (`integer`).
- **Important:** Audio output is untouched — use it to compare original vs filtered curves or to feed filtered values into visuals.

### `setaudiofilter(enabled, [filterType], [cutoff], [q])`
**Purpose:** Turn on/off the audible output filter.

- **Parameters:** same type list, but no `filterId` (there is only one audible filter at a time).
- **Returns:** nothing.
- **Behaviour:** Changing any parameter rebuilds the biquad state to avoid pops.

```lua
setaudiofilter(true, "lowpass", 1200.0, 0.707)
-- later on
setaudiofilter(false)   -- back to the raw mix
```

### `getaudiofilter()`
**Purpose:** Inspect the current audible filter configuration.

- **Returns:** table `{ enabled, filterType, cutoff, q }`.
- **Usage:** Display current settings or gate UI controls.

```lua
local filter = getaudiofilter()
if filter.enabled then
    drawtext(8, 8, string.format("%s %.0f Hz Q=%.2f", filter.filterType, filter.cutoff, filter.q), 0x27)
end
```

---

## 5. Sample Conversion Toolkit
These small helpers keep conversions consistent when you need floats, unsigned bytes, or stereo/mono transforms.

| Function | What it does |
| --- | --- |
| `audiosampletofloat(sample)` | Convert signed sample to `-1.0 … 1.0` float (with clamping). |
| `floattosample(floatValue)` | Convert normalised float back to signed 16-bit sample. |
| `audiosampletouint8(sample)` | Map sample to unsigned byte (0–255, silence at 128). |
| `uint8tosample(uint8Value)` | Inverse of the above. |
| `normalizeaudiosample(sample, [maxValue])` | Scale sample so its peak is `maxValue` (default 32767). |
| `monotostereo(monoSample)` | Duplicate a mono sample into `{ left = sample, right = sample }`. |
| `stereotomono(leftSample, rightSample)` | Average two samples to produce a mono value. |

```lua
local sample = getaudiosample()
local asFloat   = audiosampletofloat(sample)
local quieter   = normalizeaudiosample(sample, 16383)
local asUint8   = audiosampletouint8(sample)
local stereo    = monotostereo(sample)
local monoAgain = stereotomono(stereo.left, stereo.right)
```

---

## See Also
- **[Monitoring Functions](Monitoring-Functions)** — Frame timing helpers including `getfps()` and `gettimedelta()`, great companions for audio-driven visuals.
- **[Input Functions](Input-Functions)** — Detect player input while you react to music or rhythm.
- **[ROM Information Functions](ROM-Info-Functions)** — Mapper, battery, and Game Genie helpers for deeper cartridge metadata.