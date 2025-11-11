# Audio Functions

The Audio Functions expose everything needed to inspect, analyse, and manipulate the NES audio pipeline in FCE360 Enhanced. They cover mixed-audio access, per-channel analytics, fast Fourier transforms, output filtering, and a suite of sample conversion helpers.

## Audio State & Mixed Sample Access

### `getaudioenabled()`
Checks whether the emulator is currently generating audio. Returns `true` when sound is active and `false` when the master audio setting is disabled.

- **Returns:** `boolean`
- **Typical uses:** pause audio-driven overlays, skip rhythm logic while muted.

```lua
if not getaudioenabled() then
    drawtext(8, 8, "Audio disabled", 0x16)
    return
end
```

### `getaudiosample([index])`
Fetches a single sample from the mixed audio buffer. Pass an optional index (oldest = `0`, newest = `count-1`, negative indices count from the end). Defaults to the most recent sample.

- **Returns:** `integer` (signed 32-bit sample, `0` if audio is disabled)
- **Notes:** values can exceed ±32767 when filters or expansion audio boost the mix.

```lua
local sample = getaudiosample()         -- latest
local first = getaudiosample(0)        -- oldest
local almostLast = getaudiosample(-2)
```

### `getaudiobuffer([count])`
Returns a Lua array of samples from the mixed buffer (oldest → newest). Supply `count` (max 256) or omit it to grab the entire buffer.

- **Returns:** `table` of integers (empty when audio is disabled)
- **Uses:** oscilloscopes, waveform displays, batch statistics.

```lua
local buffer = getaudiobuffer(64)
for i, s in ipairs(buffer) do
    -- draw waveform here
end
```

### `getaudiosampleleft()` / `getaudiosampleright()`
Expose the left/right versions of the mixed sample. NES audio is mono, so both return identical values today; they exist for API parity and future stereo support.

```lua
local left = getaudiosampleleft()
local right = getaudiosampleright()
```

## NES Channel Inspection & Analysis

### `getaudiochannel(channel)`
Returns detailed real-time registers for an APU channel (`0` Pulse 1, `1` Pulse 2, `2` Triangle, `3` Noise, `4` DMC).

- **Returns:** table with fields such as `name`, `enabled`, `lengthCounter`, duty/sweep settings, DMC sample state, etc.
- **Perfect for:** channel monitors, debugging missing instruments, visual overlays.

```lua
local ch = getaudiochannel(0)
if ch.enabled then
    drawtext(8, 8, string.format("%s period %d", ch.name, ch.period), 0x27)
end
```

### `getaudiochannelsample(channel)`
Extracts a pre-mix sample from one channel. Useful for isolating an instrument without touching the final mix.

- **Returns:** `integer` (0 when channel is silent/disabled)

```lua
local pulse1 = getaudiochannelsample(0)
local triangle = getaudiochannelsample(2)
```

### `getaudiochannelfft(channel, [size])`
Runs a radix-2 FFT on the per-channel sample history (stored at 60 Hz). `size` must be a power of two between 32 and 512.

- **Returns:** table containing `magnitude`, `phase`, `size`, `sampleRate` (60 Hz), `frequencyResolution`, and the analysed `channel`.
- **Notes:** captures envelope / frequency content of the channel rather than the high-rate mixed waveform.

```lua
local fft = getaudiochannelfft(0, 256)
if fft.magnitude then
    local peakMag, peakBin = 0, 1
    for i, mag in ipairs(fft.magnitude) do
        if mag > peakMag then peakMag, peakBin = mag, i end
    end
    local freq = (peakBin - 1) * fft.frequencyResolution
    drawtext(8, 8, string.format("Pulse1 peak %.2f Hz", freq), 0x27)
end
```

### `getaudiofft([size])`
Performs an FFT on the mixed audio output (full sample rate). Defaults to 256-point analysis (powers of two between 32 and 512).

- **Returns:** table with `magnitude`, `phase`, `size`, `sampleRate`, `frequencyResolution`.
- **Use cases:** spectrum analysers, audio visualisers tied to final mix.

## Filtering & Output Control

### `getaudiofiltered([filterType], [cutoff], [q], [filterId])`
Applies a biquad filter to the current mixed sample for analysis only (does **not** alter audible output). `filterType` is one of `lowpass`, `highpass`, `bandpass`, `notch`; `filterId` (0-9) keeps independent state per stream.

- **Returns:** filtered sample (`integer`)
- **Great for:** comparing original vs filtered signals, filtered waveform visuals.

### `setaudiofilter(enabled, [filterType], [cutoff], [q])`
Turns on/off the **audible** output filter. Same filter types as above; parameters reset the biquad state when changed.

```lua
setaudiofilter(true, "lowpass", 1200.0, 0.707)
-- ... later ...
setaudiofilter(false)  -- return to unfiltered audio
```

### `getaudiofilter()`
Reports the current output-filter configuration.

- **Returns:** `{ enabled, filterType, cutoff, q }`

```lua
local f = getaudiofilter()
if f.enabled then
    drawtext(8, 8, string.format("%s %.0fHz Q=%.2f", f.filterType, f.cutoff, f.q), 0x27)
end
```

## Sample Conversion Helpers

These utilities convert between integer samples, floats, and 8-bit representations, and include helpers for stereo/mono conversion.

| Function | Description |
| --- | --- |
| `audiosampletofloat(sample)` | Normalises an integer sample to `-1.0…1.0`. |
| `floattosample(floatValue)` | Converts a normalised float back to 16‑bit signed sample. |
| `audiosampletouint8(sample)` | Maps signed sample to unsigned 8‑bit (0–255, silence=128). |
| `uint8tosample(uint8Value)` | Inverse of `audiosampletouint8()`. |
| `normalizeaudiosample(sample, [maxValue])` | Rescales a sample to `-maxValue…+maxValue` (defaults to 32767). |
| `monotostereo(monoSample)` | Returns `{ left = sample, right = sample }`. |
| `stereotomono(leftSample, rightSample)` | Averages two samples and returns a mono equivalent. |

```lua
local sample = getaudiosample()
local floatVal = audiosampletofloat(sample)
local quietSample = normalizeaudiosample(sample, 16383)   -- half volume
local uint8Val = audiosampletouint8(sample)
local stereo = monotostereo(sample)
local mono = stereotomono(stereo.left, stereo.right)
```

## See Also

- [Monitoring Functions](Monitoring-Functions) – FPS, frame timing, and audio enable checks.
- [Input Functions](Input-Functions) – For scripts that tie audio behaviour to controller input.
- [ROM Information Functions](ROM-Info-Functions) – Game metadata (mapper, battery, etc.).