# Monitoring Functions

The Monitoring Functions provide access to performance metrics, timing information, screen dimensions, and audio monitoring capabilities. These functions are essential for creating performance overlays, timing systems, audio visualizations, and debugging tools.

## Performance and Timing Functions

### `getfps()`
Returns the current frame rate as a floating-point number. The FPS is recalculated every second.

**Parameters:** None

**Returns:** 
- `number` - Current FPS value (typically 60.0 for normal speed, 120.0 for 2× fast-forward, etc.)

**Notes:**
- The FPS value is updated once per second, so rapid calls within the same second will return the same value.
- During fast-forward (RT trigger), FPS will reflect the increased emulation speed.
- During pause, FPS should remain stable (may show the last calculated value before pause).

**Example:**
```lua
local fps = getfps()
drawtext(4, 4, string.format("FPS: %.1f", fps), 0x39)
```

**Advanced Example:**
```lua
local lastFPS = 0
local fpsHistory = {}

function gui()
    local fps = getfps()
    
    -- Track FPS history for averaging
    table.insert(fpsHistory, fps)
    if #fpsHistory > 60 then
        table.remove(fpsHistory, 1)
    end
    
    -- Calculate average
    local sum = 0
    for i = 1, #fpsHistory do
        sum = sum + fpsHistory[i]
    end
    local avgFPS = sum / #fpsHistory
    
    drawtext(4, 4, string.format("FPS: %.1f", fps), 0x39)
    drawtext(4, 12, string.format("Avg: %.1f", avgFPS), 0x30)
end
```

### `getframecount()`
Gets the total frame count since the game started. Returns the number of frames that have been emulated since the ROM was loaded. Useful for timing, frame-accurate scripts, and tracking game progress.

**Parameters:** None

**Returns:**
- `integer` - Total number of frames emulated since game start
- Starts at 0 when a ROM is loaded
- Increments every frame during emulation
- Resets to 0 when the game is closed or a new ROM is loaded

**Notes:**
- The frame counter increments every frame during normal emulation
- The counter continues to increment during fast-forward and rewind
- The counter resets to 0 when you close the game or load a new ROM
- Useful for frame-accurate timing in TAS (Tool-Assisted Speedrun) scripts
- Can be used to calculate elapsed time: `seconds = frameCount / 60.0`
- The counter is independent of pause state (continues counting even when paused, if frames are being processed)

**Example: Display Frame Count:**
```lua
function gui()
    local frames = getframecount()
    drawtext(4, 4, string.format("Frames: %d", frames), 0x20)
end
```

**Example: Calculate Elapsed Time:**
```lua
function gui()
    local frames = getframecount()
    local seconds = math.floor(frames / 60)
    local minutes = math.floor(seconds / 60)
    local hours = math.floor(minutes / 60)
    
    drawtext(4, 4, string.format("Frames: %d", frames), 0x20)
    
    if hours > 0 then
        drawtext(4, 14, string.format("Time: %d:%02d:%02d", hours, minutes % 60, seconds % 60), 0x29)
    elseif minutes > 0 then
        drawtext(4, 14, string.format("Time: %d:%02d", minutes, seconds % 60), 0x29)
    else
        drawtext(4, 14, string.format("Time: %d sec", seconds), 0x29)
    end
end
```

**Example: Frame-Accurate Timing:**
```lua
function gui()
    local frames = getframecount()
    
    -- Perform action at specific frame
    if frames == 60 then
        print("One second has passed!")
    end
    
    -- Perform action every N frames
    if frames % 180 == 0 then  -- Every 3 seconds
        print(string.format("Frame %d: 3 seconds passed", frames))
    end
    
    drawtext(4, 4, string.format("Frame: %d", frames), 0x20)
end
```

### `getelapsedframes()`
Gets elapsed frames since game start. Returns the total number of frames that have elapsed since the ROM was loaded. This function is functionally identical to `getframecount()` but provides a name that pairs with `getelapsedtime()` for consistency.

**Parameters:** None

**Returns:**
- `integer` - Total number of frames that have elapsed since game start
- Starts at 0 when a ROM is loaded
- Increments every frame during emulation
- Resets to 0 when the game is closed or a new ROM is loaded

**Notes:**
- This function returns the same value as `getframecount()` - it's an alternative name for consistency with `getelapsedtime()`
- The frame counter increments every frame during normal emulation
- The counter continues to increment during fast-forward and rewind
- The counter resets to 0 when you close the game or load a new ROM
- Useful for frame-accurate timing in TAS (Tool-Assisted Speedrun) scripts
- Can be used to calculate elapsed time: `seconds = elapsedFrames / 60.0`
- The counter is independent of pause state (continues counting even when paused, if frames are being processed)
- Use this function when you want to pair it with `getelapsedtime()` for consistent naming

**Example: Display Elapsed Frames:**
```lua
function gui()
    local frames = getelapsedframes()
    drawtext(4, 4, string.format("Elapsed Frames: %d", frames), 0x20)
end
```

**Example: Pair with getelapsedtime():**
```lua
function gui()
    local frames = getelapsedframes()
    local time = getelapsedtime()
    
    drawtext(4, 4, string.format("Frames: %d", frames), 0x20)
    drawtext(4, 14, string.format("Time: %.2f sec", time), 0x29)
end
```

**Example: Calculate Elapsed Time from Frames:**
```lua
function gui()
    local frames = getelapsedframes()
    local seconds = math.floor(frames / 60)
    local minutes = math.floor(seconds / 60)
    local hours = math.floor(minutes / 60)
    
    drawtext(4, 4, string.format("Elapsed Frames: %d", frames), 0x20)
    
    if hours > 0 then
        drawtext(4, 14, string.format("Time: %d:%02d:%02d", hours, minutes % 60, seconds % 60), 0x29)
    elseif minutes > 0 then
        drawtext(4, 14, string.format("Time: %d:%02d", minutes, seconds % 60), 0x29)
    else
        drawtext(4, 14, string.format("Time: %d sec", seconds), 0x29)
    end
end
```

### `getframecycles()`
Gets the number of CPU cycles executed in the current frame. Returns the cycle count for the most recently completed frame. Useful for cycle-accurate timing, performance analysis, and understanding CPU load per frame.

**Parameters:** None

**Returns:**
- `integer` - Number of CPU cycles executed in the current frame
- Typical value: ~29,782 cycles per NTSC frame (varies slightly with DMC/DMA activity)
- The value represents cycles accumulated during frame emulation
- Returns the latched value from the last completed frame when called from `gui()` callback

**Notes:**
- The NES CPU runs at approximately 1.79 MHz (NTSC)
- At 60.0988 Hz frame rate, each frame contains approximately 29,782 CPU cycles
- The cycle count is latched at the end of each frame before the counter resets
- When called from `gui()` (which runs after frame completion), returns the latched value
- When called during frame emulation (e.g., from `beforeframe()`), returns the live accumulating value
- Cycle count can vary slightly between frames due to DMC (Delta Modulation Channel) DMA and other timing-sensitive operations
- Useful for cycle-accurate scripts, performance profiling, and understanding CPU utilization

**Example: Display Frame Cycles:**
```lua
function gui()
    local cycles = getframecycles()
    drawtext(4, 4, string.format("Cycles: %d", cycles), 0x20)
end
```

**Example: Performance Monitoring:**
```lua
function gui()
    local frames = getframecount()
    local cycles = getframecycles()
    local fps = getfps()
    
    -- Display performance metrics
    drawtext(4, 4, string.format("Frame: %d", frames), 0x20)
    drawtext(4, 14, string.format("Cycles: %d", cycles), 0x29)
    drawtext(4, 24, string.format("FPS: %.1f", fps), 0x37)
    
    -- Calculate CPU utilization (approximate)
    local expectedCycles = 29782  -- Typical NTSC frame
    local utilization = (cycles / expectedCycles) * 100
    drawtext(4, 34, string.format("CPU: %.1f%%", utilization), 0x2E)
end
```

### `getelapsedtime()`
Gets the elapsed time since the game started in seconds. Returns a floating-point number representing the total time that has passed since the ROM was loaded. Useful for timers, elapsed time displays, and time-based script logic.

**Parameters:** None

**Returns:**
- `number` (float) - Elapsed time in seconds since game start
- Starts at 0.0 when a ROM is loaded
- Increments continuously during emulation
- Calculated from frame count divided by NTSC frame rate (60.0988118623484 Hz)
- Resets to 0.0 when the game is closed or a new ROM is loaded

**Notes:**
- The time is calculated from the total frame count divided by the NTSC frame rate
- Provides sub-second precision (milliseconds)
- Time continues to advance during fast-forward and rewind
- Useful for creating timers, stopwatches, and time-based game logic
- Can be formatted into hours:minutes:seconds for display
- More convenient than manually calculating from `getframecount() / 60.0988`

**Example: Display Elapsed Time:**
```lua
function gui()
    local time = getelapsedtime()
    drawtext(4, 4, string.format("Time: %.2f sec", time), 0x20)
end
```

**Example: Format as Hours:Minutes:Seconds:**
```lua
function gui()
    local time = getelapsedtime()
    local totalSeconds = math.floor(time)
    local hours = math.floor(totalSeconds / 3600)
    local minutes = math.floor((totalSeconds % 3600) / 60)
    local seconds = totalSeconds % 60
    
    if hours > 0 then
        drawtext(4, 4, string.format("Time: %d:%02d:%02d", hours, minutes, seconds), 0x20)
    elseif minutes > 0 then
        drawtext(4, 4, string.format("Time: %d:%02d", minutes, seconds), 0x20)
    else
        drawtext(4, 4, string.format("Time: %d sec", seconds), 0x20)
    end
end
```

### `sleepframes(frames)`
Delays script execution for N frames by pausing emulation. The game will freeze during the sleep period, and script callbacks (`beforeframe()`, `gui()`, `script()`) will be skipped until the sleep duration completes. Useful for frame-accurate delays and timing control.

**Parameters:**
- `frames` (integer) - Number of frames to sleep
  - Must be >= 0
  - Sleep duration is calculated based on NTSC frame rate (60.0988118623484 Hz)
  - Each frame is approximately 16.639 milliseconds

**Returns:** Nothing (nil)

**Notes:**
- **Pauses emulation during sleep** - The game will freeze while sleeping
- Sleep duration is tracked by time (not frame count) since frames don't advance while paused
- The original pause state is preserved - if the game was already paused, it will remain paused after sleep completes
- Script callbacks are skipped during sleep - `beforeframe()`, `gui()`, and `script()` will not execute
- Sleep completes automatically when the specified duration elapses
- Useful for creating frame-accurate delays, cutscenes, or timed sequences
- Can be used to synchronize script actions with specific frame timings

**Example: Basic Sleep:**
```lua
function gui()
    local frame = getframecount()
    
    -- Sleep for 60 frames (~1 second) every 180 frames
    if frame % 180 == 0 then
        print(string.format("Frame %d: Sleeping for 60 frames", frame))
        sleepframes(60)
        print("Sleep complete, resuming")
    end
    
    drawtext(4, 4, string.format("Frame: %d", frame), 0x20)
end
```

### `gettime()`
Gets the current system time in milliseconds since system boot. Returns an integer representing the number of milliseconds that have elapsed since the system started. Useful for time-based logic, timestamps, and relative time measurements.

**Parameters:** None

**Returns:**
- `integer` - Current system time in milliseconds since system boot
- Value increases continuously while the system is running
- Useful for calculating time differences and implementing time-based logic
- Note: This returns milliseconds since system boot, not since Unix epoch

**Notes:**
- Returns milliseconds since system boot (not since Unix epoch)
- Useful for relative time measurements within a session
- Can be used to calculate time differences between events
- Value wraps around after approximately 49.7 days of continuous operation
- More precise than `getelapsedtime()` for short intervals (millisecond precision)
- System time continues to advance even when emulation is paused
- Useful for implementing debouncing, throttling, and periodic actions

**Example: Basic Time Display:**
```lua
function gui()
    local time = gettime()
    drawtext(4, 4, string.format("Time: %d ms", time), 0x20)
end
```

**Example: Periodic Action (Every 3 Seconds):**
```lua
local lastActionTime = nil

function gui()
    local currentTime = gettime()
    
    -- Initialize on first frame
    if lastActionTime == nil then
        lastActionTime = currentTime
    end
    
    -- Perform action every 3000 milliseconds (3 seconds)
    if currentTime - lastActionTime >= 3000 then
        print(string.format("Action at %d ms", currentTime))
        lastActionTime = currentTime
    end
    
    drawtext(4, 4, string.format("Time: %d ms", currentTime), 0x20)
end
```

### `gettimedelta()`
Gets the time since the last frame in seconds. Returns a floating-point number representing the elapsed time between the current frame and the previous frame. Essential for delta time calculations, physics simulations, and frame-independent movement.

**Parameters:** None

**Returns:**
- `number` (float) - Time since last frame in seconds
- Returns `0.0` on the first call (no previous frame to compare)
- Subsequent calls return the actual time difference
- Typical values: ~0.0167 seconds (60 FPS) or ~0.033 seconds (30 Hz callback rate)
- Value increases when paused (time advances even when frames don't)

**Notes:**
- Returns time difference between consecutive calls to the function
- First call always returns `0.0` (no previous frame)
- Useful for frame-independent calculations (movement, physics, animations)
- Delta time allows consistent behavior regardless of frame rate
- Larger values indicate longer time between frames (frame drops, pauses)
- Smaller values indicate faster frame rate or more frequent callbacks
- Should be called every frame for accurate delta time calculations
- Essential for smooth, frame-rate independent movement and physics

**Example: Basic Delta Time Display:**
```lua
function gui()
    local delta = gettimedelta()
    drawtext(4, 4, string.format("Delta: %.4f sec", delta), 0x20)
    drawtext(4, 14, string.format("%.2f ms", delta * 1000), 0x29)
end
```

**Example: Frame-Independent Movement:**
```lua
local position = 0.0
local velocity = 100.0  -- pixels per second

function gui()
    local delta = gettimedelta()
    
    -- Move at constant velocity regardless of frame rate
    position = position + (velocity * delta)
    
    -- Wrap around screen
    if position > 240 then
        position = 0
    end
    
    drawtext(math.floor(position), 4, "X", 0x2D)
    drawtext(4, 14, string.format("Pos: %.1f (%.1f px/s)", position, velocity), 0x20)
end
```

## Screen Dimension Functions

### `getscreenwidth()`
Gets the screen width in pixels. Returns an integer representing the width of the NES screen. Useful for dynamic positioning, centering calculations, and screen-relative layouts.

**Parameters:** None

**Returns:**
- `integer` - Screen width in pixels
- Always returns `256` for NES (standard NES screen width)
- Constant value regardless of game or ROM

**Notes:**
- Returns the standard NES screen width (256 pixels)
- Useful for calculating center positions (`width / 2`)
- Essential for right-aligned text and elements
- Can be used with `getscreenheight()` for full screen dimensions
- Screen coordinates range from `0` to `width - 1` (0-255)

**Example: Center Text Horizontally:**
```lua
function gui()
    local width = getscreenwidth()
    local text = "CENTERED"
    local textWidth = gettextwidth(text)
    local x = (width - textWidth) / 2  -- Center horizontally
    drawtext(x, 100, text, 0x29)
end
```

### `getscreenheight()`
Gets the screen height in pixels. Returns an integer representing the height of the NES screen. Useful for dynamic positioning, vertical centering, and screen-relative layouts.

**Parameters:** None

**Returns:**
- `integer` - Screen height in pixels
- Always returns `240` for NES (standard NES screen height)
- Constant value regardless of game or ROM

**Notes:**
- Returns the standard NES screen height (240 pixels)
- Useful for calculating center positions (`height / 2`)
- Essential for bottom-aligned text and elements
- Can be used with `getscreenwidth()` for full screen dimensions
- Screen coordinates range from `0` to `height - 1` (0-239)

**Example: Full Screen Centering:**
```lua
function gui()
    local width = getscreenwidth()
    local height = getscreenheight()
    local text = "CENTERED"
    
    local textWidth = gettextwidth(text)
    local textHeight = gettextheight(text)
    
    local x = (width - textWidth) / 2   -- Center horizontally
    local y = (height - textHeight) / 2  -- Center vertically
    
    drawtext(x, y, text, 0x29)
end
```

### `getscreensize()`
Gets screen dimensions as a table. Returns a Lua table containing both width and height values. Useful for getting both screen dimensions in a single call and for screen size queries.

**Parameters:** None

**Returns:**
- `table` - Screen dimensions table with the following structure:
  - `width` (integer) - Screen width in pixels (256 for NES)
  - `height` (integer) - Screen height in pixels (240 for NES)
  - `[1]` (integer) - Screen width in pixels (same as `width`)
  - `[2]` (integer) - Screen height in pixels (same as `height`)
- Can be accessed via named keys (`size.width`, `size.height`) or array indices (`size[1]`, `size[2]`)

**Notes:**
- Returns a table with both width and height values
- Provides convenient access to both dimensions in a single call
- Supports both named key access (`size.width`, `size.height`) and array index access (`size[1]`, `size[2]`)
- More efficient than calling `getscreenwidth()` and `getscreenheight()` separately
- Useful for functions that need both dimensions at once
- Table values are constant (256 x 240 for NES)

**Example: Basic Usage:**
```lua
local size = getscreensize()
print(string.format("Screen: %d x %d", size.width, size.height))
```

**Example: Calculate Center:**
```lua
function gui()
    local size = getscreensize()
    local centerX = size.width / 2
    local centerY = size.height / 2
    
    drawtext(centerX - 20, centerY, "CENTER", 0x29)
end
```

## Audio Monitoring Functions

### `getaudioenabled()`
Checks whether the emulator's audio output is enabled. Returns `true` when sound generation is active and `false` when audio has been globally disabled. Ideal for scripts that respond to audio availability or need to pause timing when the user mutes sound.

**Parameters:** None

**Returns:**
- `boolean` - `true` if audio output is enabled, `false` if audio is disabled.

**Notes:**
- Mirrors the emulator's master sound setting (`FSettings.SndRate != 0`).
- Value remains consistent for the entire frame; safe to read from any Lua callback.
- Useful for gating rhythm-based overlays, metronomes, or audio-driven automation when sound is muted.
- Combine with `gettimedelta()` or `sleepframes()` for precise timing that only runs when audio is active.
- Registered in both `InitLua()` and `EnsureLuaInit()` for consistent availability.

**Example: Log audio state changes**
```lua
local lastState

function script()
    local enabled = getaudioenabled()
    if enabled ~= lastState then
        print(string.format("Audio is now %s", enabled and "enabled" or "disabled"))
        lastState = enabled
    end
end
```

### `getaudiosample([index])`
Retrieves an audio sample from the emulator's final mix buffer. Can access any sample in the buffer by index, or returns the most recent sample by default. Returns the raw integer value that can be used for audio visualization, peak detection, or real-time audio analysis in Lua scripts.

**Parameters:**
- `index` (integer, optional): Buffer index to retrieve
  - Default: `-1` (last/newest sample in buffer) - backward compatible with original behavior
  - `0` = oldest sample in buffer
  - `count-1` = newest sample in buffer
  - `-1` = last sample (default, same as `count-1`)
  - Negative indices count from end: `-1` = last, `-2` = second-to-last, etc.
  - Index is automatically clamped to valid buffer range

**Returns:**
- `integer` - Audio sample value (signed 32-bit, typically within ±32767 range)
  - Returns `0` when audio is disabled (`getaudioenabled()` is `false`)
  - Returns `0` when audio buffer is empty
  - Sample values can exceed ±32767 if filters or expansion audio boost the mix

**Notes:**
- Samples are provided in the same format that is sent to the audio output pipeline.
- When audio is disabled (`getaudioenabled()` is `false`), this function returns `0`.
- Values can exceed ±32767 if filters or expansion audio boost the mix; clamp or normalize in Lua as needed.
- Read once per frame for VU meters, or multiple times inside `script()` when running at 60 Hz to build short buffers.
- **Backward compatible**: Calling without parameters returns the last sample (same as original behavior).
- **Buffer access**: Use index parameter to access any sample in the buffer for waveform analysis.
- **Negative indices**: Support for Python-style negative indexing (counts from end of buffer).
- Registered in both `InitLua()` and `EnsureLuaInit()` for consistent availability.
- Useful for:
  - Audio visualization (oscilloscopes, waveforms, VU meters)
  - Peak level detection
  - Audio-reactive visual effects
  - Real-time audio analysis in Lua scripts
  - Waveform analysis with buffer access

**Example: Simple level bar**
```lua
function gui()
    if not getaudioenabled() then
        drawtext(8, 8, "Audio disabled", 0x16)
        return
    end
    
    local sample = getaudiosample()
    local level = math.min(math.abs(sample) / 32768, 1.0)
    local barWidth = math.floor(level * 200)
    
    fillrect(16, 40, 200, 10, 0x21)        -- background
    fillrect(16, 40, barWidth, 10, 0x27)   -- level bar
    drawtext(16, 52, string.format("Level: %.2f", level), 0x20)
end
```

**Example: Buffer access with index parameter**
```lua
function gui()
    if not getaudioenabled() then
        return
    end
    
    -- Get different samples from buffer
    local lastSample = getaudiosample()      -- Last sample (default)
    local firstSample = getaudiosample(0)     -- Oldest sample
    local middleSample = getaudiosample(-10)   -- 10 samples from end
    
    drawtext(4, 4, string.format("Last: %d", lastSample), 0x29)
    drawtext(4, 16, string.format("First: %d", firstSample), 0x37)
    drawtext(4, 28, string.format("Middle: %d", middleSample), 0x2E)
end
```

### `getaudiobuffer([count])`
Retrieves multiple audio samples from the buffer as a Lua table. Useful for waveform visualization, oscilloscope displays, and batch audio analysis operations.

**Parameters:**
- `count` (integer, optional): Number of samples to retrieve
  - Default: All available samples in buffer
  - Maximum: 256 samples (automatically clamped)
  - Returns samples starting from oldest (index 0) to newest

**Returns:**
- `table` - 1-indexed Lua table containing sample values
  - Returns empty table `{}` when audio is disabled
  - Returns empty table `{}` when buffer is empty
  - Table indices are 1, 2, 3, ... up to `count` (Lua-style 1-indexing)
  - Each table entry contains a signed 32-bit integer sample value

**Notes:**
- Samples are provided in the same format that is sent to the audio output pipeline.
- When audio is disabled (`getaudioenabled()` is `false`), this function returns an empty table.
- **Efficient batch access**: More efficient than calling `getaudiosample(index)` multiple times in a loop.
- **Table format**: Returns 1-indexed table (Lua standard) for easy iteration with `ipairs()`.
- **Sample order**: Samples are returned in chronological order (oldest first, newest last).
- **Maximum limit**: Limited to 256 samples per call to prevent excessive memory usage.
- Registered in both `InitLua()` and `EnsureLuaInit()` for consistent availability.
- Useful for:
  - Waveform visualization (drawing complete waveforms)
  - Oscilloscope displays
  - Batch audio analysis (calculating averages, peaks, etc.)
  - VU meters with multiple sample averaging
  - Audio spectrum analysis preparation

**Example: Waveform visualization**
```lua
function gui()
    if not getaudioenabled() then
        return
    end
    
    -- Get 64 samples for waveform display
    local buffer = getaudiobuffer(64)
    
    if #buffer > 1 then
        local startX = 4
        local startY = 100
        local width = 200
        local height = 60
        local centerY = startY + height / 2
        
        -- Draw waveform
        for i = 1, #buffer - 1 do
            local x1 = startX + (i - 1) * (width / (#buffer - 1))
            local x2 = startX + i * (width / (#buffer - 1))
            local y1 = centerY - (buffer[i] / 32768 * height / 2)
            local y2 = centerY - (buffer[i + 1] / 32768 * height / 2)
            
            drawline(x1, y1, x2, y2, 0x27)
        end
    end
end
```

### `getaudiosampleleft()`
Retrieves the left channel audio sample from the emulator's final mix buffer. For NES (mono audio), this returns the same value as `getaudiosample()` since NES audio is mono and duplicated to both channels.

**Parameters:** None

**Returns:**
- `integer` - Left channel audio sample value (signed 32-bit, typically within ±32767 range)
  - Returns `0` when audio is disabled (`getaudioenabled()` is `false`)
  - Returns `0` when audio buffer is empty
  - For NES: Same value as `getaudiosample()` (mono audio)

**Notes:**
- **NES is mono**: NES audio is fundamentally mono, so left and right channels contain identical samples.
- **Future compatibility**: Function provided for stereo API compatibility and potential future stereo support.
- When audio is disabled (`getaudioenabled()` is `false`), this function returns `0`.
- Sample values can exceed ±32767 if filters or expansion audio boost the mix.
- Registered in both `InitLua()` and `EnsureLuaInit()` for consistent availability.
- Useful for:
  - Stereo API compatibility in scripts
  - Future-proofing for potential stereo audio support
  - Scripts that need explicit channel separation (even if currently identical)

**Example: Stereo-compatible audio display**
```lua
function gui()
    if not getaudioenabled() then
        return
    end
    
    local left = getaudiosampleleft()
    local right = getaudiosampleright()
    
    -- Display both channels (will be identical for NES)
    drawtext(4, 4, string.format("Left: %d", left), 0x29)
    drawtext(4, 16, string.format("Right: %d", right), 0x37)
    
    -- Note: For NES, left == right (mono audio)
end
```

### `getaudiosampleright()`
Retrieves the right channel audio sample from the emulator's final mix buffer. For NES (mono audio), this returns the same value as `getaudiosample()` since NES audio is mono and duplicated to both channels.

**Parameters:** None

**Returns:**
- `integer` - Right channel audio sample value (signed 32-bit, typically within ±32767 range)
  - Returns `0` when audio is disabled (`getaudioenabled()` is `false`)
  - Returns `0` when audio buffer is empty
  - For NES: Same value as `getaudiosample()` (mono audio)

**Notes:**
- **NES is mono**: NES audio is fundamentally mono, so left and right channels contain identical samples.
- **Future compatibility**: Function provided for stereo API compatibility and potential future stereo support.
- When audio is disabled (`getaudioenabled()` is `false`), this function returns `0`.
- Sample values can exceed ±32767 if filters or expansion audio boost the mix.
- Registered in both `InitLua()` and `EnsureLuaInit()` for consistent availability.
- Useful for:
  - Stereo API compatibility in scripts
  - Future-proofing for potential stereo audio support
  - Scripts that need explicit channel separation (even if currently identical)

**Example: Stereo-compatible audio display**
```lua
function gui()
    if not getaudioenabled() then
        return
    end
    
    local left = getaudiosampleleft()
    local right = getaudiosampleright()
    
    -- Display both channels (will be identical for NES)
    drawtext(4, 4, string.format("Left: %d", left), 0x29)
    drawtext(4, 16, string.format("Right: %d", right), 0x37)
    
    -- Note: For NES, left == right (mono audio)
end
```

### `getaudiochannel(channel)`
Gets detailed state information for a specific NES APU (Audio Processing Unit) channel. Returns a table containing channel-specific properties such as enabled status, register values, length counters, and other channel parameters. Useful for audio analysis, channel monitoring, debugging audio issues, and creating detailed audio visualizations.

**Parameters:**
- `channel` (integer, required): Channel number (0-4)
  - `0` = Pulse 1 (Square 1)
  - `1` = Pulse 2 (Square 2)
  - `2` = Triangle
  - `3` = Noise
  - `4` = DMC (Delta Modulation Channel)

**Returns:**
- `table` - Channel information table with the following structure:
  - **All channels:**
    - `name` (string) - Channel name ("Pulse1", "Pulse2", "Triangle", "Noise", "DMC")
    - `enabled` (boolean) - Whether the channel is currently enabled
    - `channel` (integer) - Channel number (0-4)
    - `lengthCounter` (integer) - Length counter value (channels 0-3 only)
  - **Pulse channels (0, 1) only:**
    - `dutyCycle` (integer) - Duty cycle (0-3)
    - `volume` (integer) - Volume level (0-15)
    - `constantVolume` (boolean) - Whether constant volume mode is enabled
    - `sweepEnabled` (boolean) - Whether frequency sweep is enabled
    - `sweepPeriod` (integer) - Sweep period (0-7)
    - `sweepNegate` (boolean) - Whether sweep negates frequency
    - `sweepShift` (integer) - Sweep shift amount (0-7)
    - `period` (integer) - Frequency period (combined from periodLow and periodHigh)
    - `periodLow` (integer) - Low byte of period
    - `periodHigh` (integer) - High 3 bits of period
    - `lengthCounterHalt` (boolean) - Whether length counter is halted
  - **Triangle channel (2) only:**
    - `linearCounterReload` (integer) - Linear counter reload value (0-127)
    - `linearCounterControl` (boolean) - Linear counter control flag
    - `period` (integer) - Frequency period (combined from periodLow and periodHigh)
    - `periodLow` (integer) - Low byte of period
    - `periodHigh` (integer) - High 3 bits of period
    - `lengthCounterHalt` (boolean) - Whether length counter is halted
  - **Noise channel (3) only:**
    - `volume` (integer) - Volume level (0-15)
    - `constantVolume` (boolean) - Whether constant volume mode is enabled
    - `period` (integer) - Noise period (0-15)
    - `loopNoise` (boolean) - Whether noise loop mode is enabled
    - `lengthCounterHalt` (boolean) - Whether length counter is halted
  - **DMC channel (4) only:**
    - `irqEnabled` (boolean) - Whether IRQ generation is enabled
    - `loop` (boolean) - Whether sample looping is enabled
    - `period` (integer) - DMC period (0-15)
    - `directLoad` (integer) - Direct load value (0-127)
    - `sampleAddress` (integer) - Sample start address (0xC000-0xFFC0)
    - `sampleLength` (integer) - Sample length in bytes
    - `remainingSize` (integer) - Remaining bytes to play
    - `active` (boolean) - Whether DMC is currently playing

**Notes:**
- Returns a table with channel-specific information based on the channel type
- When audio is disabled (`getaudioenabled()` is `false`), returns basic channel info with `enabled = false`
- Channel register values are read from the APU's internal PSG register array
- Length counter values are real-time and update as the channel plays
- Period values determine the frequency/pitch of the channel
- DMC channel information includes sample playback state
- Throws an error if `channel` is outside the valid range (0-4)
- Useful for debugging audio issues, monitoring channel activity, and creating detailed audio analysis tools

**Example: Monitor All Channels:**
```lua
function gui()
    if not getaudioenabled() then
        return
    end
    
    local y = 4
    local channelNames = {"Pulse1", "Pulse2", "Triangle", "Noise", "DMC"}
    
    for i = 0, 4 do
        local ch = getaudiochannel(i)
        local color = ch.enabled and 0x27 or 0x10
        drawtext(4, y, string.format("%s: %s", ch.name, ch.enabled and "ON" or "OFF"), color)
        y = y + 10
    end
end
```

### `getaudiochannelsample(channel)`
Gets the last sample from a specific NES APU channel before mixing. This function extracts individual channel samples before they are combined into the final mixed audio output. Useful for channel-specific audio visualization, isolating individual channel waveforms, and analyzing each channel's contribution to the final mix.

**Parameters:**
- `channel` (integer, required): Channel number (0-4)
  - `0` = Pulse 1 (Square 1)
  - `1` = Pulse 2 (Square 2)
  - `2` = Triangle
  - `3` = Noise
  - `4` = DMC (Delta Modulation Channel)

**Returns:**
- `integer` - Sample value (32-bit signed, typically within 16-bit range)
  - Returns the last representative sample from the specified channel
  - Sample values are computed from the channel's current state (duty cycle, volume, frequency, etc.)
  - Values are scaled to be comparable to mixed audio samples
  - Returns `0` when audio is disabled or channel is not producing output

**Notes:**
- Returns samples from individual channels **before** they are mixed together
- Samples are computed in real-time from the channel's current rendering state
- Each channel's sample represents its contribution before mixing with other channels
- Sample values are representative and may not exactly match the raw buffer values due to scaling
- When audio is disabled (`getaudioenabled()` is `false`), this function returns `0`
- Throws an error if `channel` is outside the valid range (0-4)
- Useful for:
  - Channel-specific audio visualization (oscilloscopes, waveforms)
  - Isolating individual channel outputs
  - Comparing individual channels vs. mixed output
  - Audio analysis and debugging
  - Creating channel-specific visual effects

**Example: Display All Channel Samples:**
```lua
function gui()
    if not getaudioenabled() then
        return
    end
    
    local y = 4
    local channelNames = {"Pulse1", "Pulse2", "Triangle", "Noise", "DMC"}
    
    for i = 0, 4 do
        local sample = getaudiochannelsample(i)
        drawtext(4, y, string.format("%s: %d", channelNames[i + 1], sample), 0x27)
        y = y + 10
    end
end
```

### `getaudiochannelfft(channel, [size])`
Performs Fast Fourier Transform (FFT) on samples from a specific NES APU channel and returns frequency domain data. This function performs channel-specific frequency analysis by analyzing individual channel samples before they are mixed into the final audio output. Uses a radix-2 FFT algorithm with Hanning window function to reduce spectral leakage. Channel samples are stored at frame rate (60 Hz) in a circular buffer, allowing for real-time frequency analysis of individual channels.

**Parameters:**
- `channel` (integer, required): Channel number (0-4)
  - `0` = Pulse 1 (Square 1)
  - `1` = Pulse 2 (Square 2)
  - `2` = Triangle
  - `3` = Noise
  - `4` = DMC (Delta Modulation Channel)
- `size` (integer, optional, default: 256): FFT size (must be power of 2)
  - Valid range: 32 to 512 (automatically rounded to nearest power of 2)
  - Limited to available buffer size (512 samples maximum)
  - Larger sizes provide better frequency resolution but require more computation
  - Common sizes: 128, 256, 512
  - If non-power-of-2 is provided, it's automatically rounded down to nearest power of 2

**Returns:**
- `table` - Frequency domain data table with the following structure:
  - `magnitude` (table, 1-indexed array) - Magnitude of each frequency bin
    - `magnitude[i]` - Magnitude of frequency bin i (0 to size/2)
    - Values represent the amplitude of each frequency component for the specific channel
    - Higher values indicate stronger presence of that frequency in the channel
    - Magnitudes are typically smaller than mixed audio FFT due to frame-rate sampling (60 Hz)
  - `phase` (table, 1-indexed array) - Phase of each frequency bin
    - `phase[i]` - Phase of frequency bin i in radians (-π to π)
    - Represents the phase angle of each frequency component
  - `size` (integer) - FFT size actually used (power of 2)
  - `sampleRate` (integer) - Effective sample rate in Hz (60 Hz, frame rate)
    - Channel samples are stored once per frame, so effective rate is frame rate
    - This is different from mixed audio FFT which uses audio sample rate (e.g., 44100 Hz)
  - `frequencyResolution` (number) - Frequency resolution in Hz per bin
    - Calculated as `sampleRate / size` (typically `60 / size`)
    - Determines how many Hz each frequency bin represents
    - Example: 60 Hz sample rate with 256-point FFT = ~0.23 Hz per bin
    - Much finer resolution than mixed audio FFT, but limited to lower frequencies
  - `channel` (integer) - Channel number that was analyzed (0-4)

**Notes:**
- Performs FFT on channel-specific samples from a circular buffer (512 samples per channel)
- Channel samples are stored once per frame (60 Hz), not at audio sample rate
- This analyzes channel activity patterns/envelopes rather than raw audio waveforms
- Uses most recent samples from the circular buffer (newest to oldest)
- Returns only the first half of frequency bins (size/2 + 1) since FFT is symmetric for real input
- Frequency bin 1 (index 1) represents DC component (0 Hz)
- Frequency bin i (index i) represents frequency: `(i - 1) * frequencyResolution` Hz
- Maximum frequency represented: `sampleRate / 2` (30 Hz for 60 Hz frame rate)
- When audio is disabled (`getaudioenabled()` is `false`), returns table with `size = 0`
- FFT computation uses double-precision floating point for accuracy
- Sample values are normalized to -1.0 to 1.0 range before FFT
- Magnitude values are typically much smaller than mixed audio FFT (e.g., 0.0001-0.01 range is normal)
- Useful for:
  - Channel-specific frequency analysis and visualization
  - Isolating individual channel frequencies from the mix
  - Detecting musical patterns and rhythms in channel activity
  - Creating channel-specific spectrum analyzers
  - Analyzing frequency content of individual channels
  - Comparing frequency characteristics between channels
  - Audio debugging and channel-specific analysis

**Example: Basic Usage:**
```lua
-- Perform FFT on Pulse 1 channel with default size (256)
local pulse1FFT = getaudiochannelfft(0)
print(string.format("Pulse 1 FFT Size: %d", pulse1FFT.size))
print(string.format("Sample Rate: %d Hz", pulse1FFT.sampleRate))
print(string.format("Frequency Resolution: %.2f Hz/bin", pulse1FFT.frequencyResolution))
```

**Example: Channel-Specific Spectrum Visualization:**
```lua
function gui()
    if not getaudioenabled() then
        return
    end
    
    -- Get FFT for Pulse 1 channel
    local fft = getaudiochannelfft(0, 256)
    if not fft.magnitude then
        return
    end
    
    -- Draw frequency spectrum bars
    local y = 100
    local height = 60
    local width = 200
    local maxBins = math.min(64, #fft.magnitude)
    
    -- Find maximum magnitude for scaling
    local maxMag = 0
    for i = 1, maxBins do
        if fft.magnitude[i] > maxMag then
            maxMag = fft.magnitude[i]
        end
    end
    
    -- Draw spectrum bars
    if maxMag > 0 then
        local barWidth = width / maxBins
        for i = 1, maxBins do
            local mag = fft.magnitude[i]
            local barHeight = (mag / maxMag) * height
            local x = 4 + (i - 1) * barWidth
            
            -- Draw bar
            for j = 0, barHeight do
                for k = 0, barWidth - 1 do
                    drawpixel(x + k, y + height - j, 0x27)
                end
            end
        end
    end
end
```

### `getaudiofft([size])`
Performs Fast Fourier Transform (FFT) on audio samples and returns frequency domain data. This function converts time-domain audio samples into frequency-domain representation, allowing for spectrum analysis, frequency visualization, and audio frequency analysis. Uses a radix-2 FFT algorithm with Hanning window function to reduce spectral leakage.

**Parameters:**
- `size` (integer, optional, default: 256): FFT size (must be power of 2)
  - Valid range: 32 to 512 (automatically rounded to nearest power of 2)
  - Larger sizes provide better frequency resolution but require more computation
  - Common sizes: 128, 256, 512
  - If non-power-of-2 is provided, it's automatically rounded down to nearest power of 2

**Returns:**
- `table` - Frequency domain data table with the following structure:
  - `magnitude` (table, 1-indexed array) - Magnitude of each frequency bin
    - `magnitude[i]` - Magnitude of frequency bin i (0 to size/2)
    - Values represent the amplitude of each frequency component
    - Higher values indicate stronger presence of that frequency
  - `phase` (table, 1-indexed array) - Phase of each frequency bin
    - `phase[i]` - Phase of frequency bin i in radians (-π to π)
    - Represents the phase angle of each frequency component
  - `size` (integer) - FFT size actually used (power of 2)
  - `sampleRate` (integer) - Audio sample rate in Hz
  - `frequencyResolution` (number) - Frequency resolution in Hz per bin
    - Calculated as `sampleRate / size`
    - Determines how many Hz each frequency bin represents
    - Example: 44100 Hz sample rate with 256-point FFT = ~172 Hz per bin

**Notes:**
- Performs real-time FFT on the most recent audio samples from the buffer
- Uses Hanning window function to reduce spectral leakage and improve frequency accuracy
- Returns only the first half of frequency bins (size/2 + 1) since FFT is symmetric for real input
- Frequency bin 1 (index 1) represents DC component (0 Hz)
- Frequency bin i (index i) represents frequency: `(i - 1) * frequencyResolution` Hz
- Maximum frequency represented: `sampleRate / 2` (Nyquist frequency)
- When audio is disabled (`getaudioenabled()` is `false`), returns table with `size = 0`
- FFT computation uses double-precision floating point for accuracy
- Sample values are normalized to -1.0 to 1.0 range before FFT
- Useful for:
  - Frequency spectrum visualization (spectrum analyzers)
  - Identifying dominant frequencies in audio
  - Audio frequency analysis and debugging
  - Real-time audio visualization effects
  - Creating frequency-domain visualizations

**Example: Basic Usage:**
```lua
-- Perform FFT with default size (256)
local fft = getaudiofft()
print(string.format("FFT Size: %d", fft.size))
print(string.format("Sample Rate: %d Hz", fft.sampleRate))
print(string.format("Frequency Resolution: %.2f Hz/bin", fft.frequencyResolution))
```

**Example: Frequency Spectrum Visualization:**
```lua
function gui()
    if not getaudioenabled() then
        return
    end
    
    local fft = getaudiofft(256)
    if not fft.magnitude then
        return
    end
    
    -- Draw frequency spectrum bars
    local y = 100
    local height = 60
    local width = 200
    local maxBins = math.min(64, #fft.magnitude)
    
    -- Find maximum magnitude for scaling
    local maxMag = 0
    for i = 1, maxBins do
        if fft.magnitude[i] > maxMag then
            maxMag = fft.magnitude[i]
        end
    end
    
    -- Draw spectrum bars
    if maxMag > 0 then
        local barWidth = width / maxBins
        for i = 1, maxBins do
            local mag = fft.magnitude[i]
            local barHeight = (mag / maxMag) * height
            local x = 4 + (i - 1) * barWidth
            
            -- Draw bar
            for j = 0, barHeight do
                for k = 0, barWidth - 1 do
                    drawpixel(x + k, y + height - j, 0x27)
                end
            end
        end
    end
end
```

**Example: Find Peak Frequency:**
```lua
function script()
    if not getaudioenabled() then
        return
    end
    
    local fft = getaudiofft(256)
    if not fft.magnitude or not fft.frequencyResolution then
        return
    end
    
    -- Find frequency with highest magnitude
    local maxMagnitude = 0
    local peakBin = 1
    for i = 1, #fft.magnitude do
        if fft.magnitude[i] > maxMagnitude then
            maxMagnitude = fft.magnitude[i]
            peakBin = i
        end
    end
    
    -- Calculate peak frequency
    local peakFreq = (peakBin - 1) * fft.frequencyResolution
    print(string.format("Peak frequency: %.1f Hz (magnitude: %.4f)", peakFreq, maxMagnitude))
end
```

**Example: Display Top Frequencies:**
```lua
function gui()
    if not getaudioenabled() then
        return
    end
    
    local fft = getaudiofft(256)
    if not fft.magnitude or not fft.frequencyResolution then
        return
    end
    
    -- Collect significant frequencies
    local freqs = {}
    for i = 2, #fft.magnitude do  -- Skip DC (bin 1)
        local mag = fft.magnitude[i]
        if mag > 0.01 then  -- Threshold
            local freq = (i - 1) * fft.frequencyResolution
            table.insert(freqs, {freq = freq, mag = mag})
        end
    end
    
    -- Sort by magnitude
    table.sort(freqs, function(a, b) return a.mag > b.mag end)
    
    -- Display top 5 frequencies
    local y = 4
    drawtext(4, y, "Top Frequencies:", 0x29)
    y = y + 12
    
    for i = 1, math.min(5, #freqs) do
        drawtext(4, y, string.format("%d. %.1f Hz (%.3f)", 
            i, freqs[i].freq, freqs[i].mag), 0x27)
        y = y + 10
    end
end
```

**Example: Frequency Band Analysis:**
```lua
function gui()
    if not getaudioenabled() then
        return
    end
    
    local fft = getaudiofft(256)
    if not fft.magnitude or not fft.frequencyResolution then
        return
    end
    
    -- Analyze frequency bands
    local lowFreq = 0    -- 0-200 Hz
    local midFreq = 0    -- 200-2000 Hz
    local highFreq = 0   -- 2000+ Hz
    
    for i = 2, #fft.magnitude do
        local freq = (i - 1) * fft.frequencyResolution
        local mag = fft.magnitude[i]
        
        if freq < 200 then
            lowFreq = lowFreq + mag
        elseif freq < 2000 then
            midFreq = midFreq + mag
        else
            highFreq = highFreq + mag
        end
    end
    
    -- Display frequency bands
    drawtext(4, 4, string.format("Low (0-200 Hz): %.3f", lowFreq), 0x27)
    drawtext(4, 14, string.format("Mid (200-2kHz): %.3f", midFreq), 0x37)
    drawtext(4, 24, string.format("High (2kHz+): %.3f", highFreq), 0x2F)
end
```

### `getaudiofiltered([filterType], [cutoff], [q], [filterId])`
Applies real-time frequency filtering to audio samples and returns the filtered sample value. This function performs frequency filtering for analysis and visualization purposes. Uses a biquad (second-order IIR) filter for efficient real-time processing. **Note:** This function returns filtered samples for analysis only - it does not affect the actual audio output. To filter the audio that plays through speakers, use `setaudiofilter()` instead.

**Parameters:**
- `filterType` (string, optional, default: "lowpass"): Filter type
  - `"lowpass"` or `"lp"` - Low-pass filter (removes high frequencies)
  - `"highpass"` or `"hp"` - High-pass filter (removes low frequencies)
  - `"bandpass"` or `"bp"` - Band-pass filter (keeps only a frequency range)
  - `"notch"` or `"bandstop"` or `"bs"` - Notch filter (removes a frequency range)
- `cutoff` (number, optional, default: 1000.0): Cutoff frequency in Hz
  - For low-pass/high-pass: Frequency where response is -3dB
  - For band-pass/notch: Center frequency of the band
  - Valid range: 1.0 to sampleRate/2 (automatically clamped)
- `q` (number, optional, default: 0.707): Q factor (quality factor)
  - Controls bandwidth/sharpness of the filter
  - Higher Q = sharper filter (narrower bandwidth)
  - Lower Q = gentler filter (wider bandwidth)
  - Valid range: 0.1 to 10.0 (automatically clamped)
- `filterId` (integer, optional, default: 0): Filter instance ID (0-9)
  - Allows maintaining separate filter states for parallel filtering
  - Each filter ID maintains its own state independently

**Returns:**
- `integer` - Filtered sample value (32-bit signed, typically within 16-bit range)
  - Returns the filtered version of the current audio sample
  - Sample values are normalized, filtered, then converted back to integer range
  - Returns `0` when audio is disabled

**Notes:**
- **Analysis only** - This function does NOT affect the actual audio output
- Uses biquad (second-order IIR) filter for efficient real-time processing
- Filter state is maintained between calls for continuous filtering
- Each `filterId` maintains independent filter state
- Filter coefficients are recalculated on every call (could be optimized)
- Based on RBJ Audio EQ Cookbook formulas
- Useful for:
  - Analyzing filtered audio data
  - Visualizing filtered waveforms
  - Comparing original vs filtered samples
  - Processing audio data in scripts
- To filter actual audio output, use `setaudiofilter()` instead

**Example: Basic Usage:**
```lua
-- Get filtered sample with default low-pass filter
local filtered = getaudiofiltered()
print(string.format("Filtered sample: %d", filtered))
```

### `setaudiofilter(enabled, [filterType], [cutoff], [q])`
Enables/disables and configures the audio output filter that affects actual audio playback. This function applies frequency filtering to the audio buffer before it's sent to the speakers, allowing you to hear the filtered audio in real-time. Uses a biquad (second-order IIR) filter for efficient processing.

**Parameters:**
- `enabled` (boolean, required): Whether to enable the output filter
  - `true` - Enable output filtering (audio will be filtered)
  - `false` - Disable output filtering (audio passes through unchanged)
- `filterType` (string, optional, default: "lowpass"): Filter type
  - `"lowpass"` or `"lp"` - Low-pass filter (removes high frequencies)
  - `"highpass"` or `"hp"` - High-pass filter (removes low frequencies)
  - `"bandpass"` or `"bp"` - Band-pass filter (keeps only a frequency range)
  - `"notch"` or `"bandstop"` or `"bs"` - Notch filter (removes a frequency range)
- `cutoff` (number, optional, default: 1000.0): Cutoff frequency in Hz
  - For low-pass/high-pass: Frequency where response is -3dB
  - For band-pass/notch: Center frequency of the band
  - Valid range: 1.0 to sampleRate/2 (automatically clamped)
- `q` (number, optional, default: 0.707): Q factor (quality factor)
  - Controls bandwidth/sharpness of the filter
  - Higher Q = sharper filter (narrower bandwidth)
  - Lower Q = gentler filter (wider bandwidth)
  - Valid range: 0.1 to 10.0 (automatically clamped)

**Returns:**
- Nothing (nil)

**Notes:**
- **Affects actual audio output** - This function modifies the audio that plays through speakers
- Filter is applied to the entire audio buffer before playback
- Filter state is maintained between frames for continuous filtering
- When `enabled` is changed or parameters are modified, filter state is reset
- Uses biquad (second-order IIR) filter for efficient real-time processing
- Based on RBJ Audio EQ Cookbook formulas
- Filter is applied in `FlushEmulateSound()` before audio is sent to output
- Useful for:
  - Real-time audio effects
  - Frequency-based audio processing
  - Creating audio filters that you can hear
  - Audio experimentation and testing

**Example: Enable Low-Pass Filter:**
```lua
-- Enable low-pass filter with 1000 Hz cutoff
setaudiofilter(true, "lowpass", 1000.0, 0.707)
print("Low-pass filter enabled")
```

### `getaudiofilter()`
Gets the current audio output filter settings. Returns a table containing the enabled state, filter type, cutoff frequency, and Q factor of the output filter.

**Parameters:**
- None

**Returns:**
- `table` - Filter settings table with the following structure:
  - `enabled` (boolean) - Whether the output filter is currently enabled
  - `filterType` (string) - Current filter type ("lowpass", "highpass", "bandpass", "notch")
  - `cutoff` (number) - Current cutoff frequency in Hz
  - `q` (number) - Current Q factor

**Notes:**
- Returns the current state of the output filter (set by `setaudiofilter()`)
- All fields are always present in the returned table
- Useful for checking filter state, displaying current settings, or conditional logic
- Returns default values if filter has never been configured

**Example: Display Filter Settings:**
```lua
function gui()
    local filter = getaudiofilter()
    
    if filter.enabled then
        drawtext(4, 4, string.format("Filter: %s", filter.filterType), 0x27)
        drawtext(4, 14, string.format("Cutoff: %.0f Hz", filter.cutoff), 0x37)
        drawtext(4, 24, string.format("Q: %.2f", filter.q), 0x37)
    else
        drawtext(4, 4, "Output Filter: DISABLED", 0x10)
    end
end
```

## Audio Conversion Functions

### `audiosampletofloat(sample)`
Converts an audio sample (integer) to a normalized float value in the range -1.0 to 1.0. This is useful for floating-point audio processing, mathematical operations, and when working with normalized audio values.

**Parameters:**
- `sample` (integer, required): Audio sample value to convert
  - Typically ranges from -32768 to 32767 (16-bit signed integer)
  - Can accept values outside this range, but will be clamped to -1.0 to 1.0

**Returns:**
- `number` (float): Normalized float value between -1.0 and 1.0
  - Value of 0.0 represents silence
  - Positive values represent positive audio samples
  - Negative values represent negative audio samples
  - Values are clamped to prevent overflow

**Notes:**
- Normalizes based on 16-bit signed integer range (32768)
- Formula: `floatValue = sample / 32768.0`
- Output is clamped to -1.0 to 1.0 range
- Useful for:
  - Floating-point audio processing
  - Mathematical operations on audio
  - Normalized audio visualization
  - Audio analysis and filtering
- To convert back to integer, use `floattosample()`

**Example: Basic Usage:**
```lua
local sample = getaudiosample()
local floatVal = audiosampletofloat(sample)
print(string.format("Sample: %d -> Float: %.6f", sample, floatVal))
```

### `floattosample(floatValue)`
Converts a normalized float value (-1.0 to 1.0) back to an audio sample (integer). This is the inverse operation of `audiosampletofloat()`.

**Parameters:**
- `floatValue` (number, required): Normalized float value to convert
  - Should be in range -1.0 to 1.0 (will be clamped if outside)
  - 0.0 represents silence
  - Positive values become positive samples
  - Negative values become negative samples

**Returns:**
- `integer`: Audio sample value (typically -32768 to 32767)
  - Clamped to prevent overflow
  - Formula: `sample = floatValue * 32768.0` (rounded to integer)

**Notes:**
- Converts from normalized float range to 16-bit signed integer range
- Input values are clamped to -1.0 to 1.0 before conversion
- Output is clamped to -32768 to 32767 to prevent overflow
- Useful for:
  - Converting processed float audio back to integer samples
  - Audio synthesis and generation
  - Applying floating-point effects to audio
- Round-trip conversion (sample -> float -> sample) may have small rounding errors

**Example: Basic Usage:**
```lua
local floatVal = 0.5  -- Half amplitude
local sample = floattosample(floatVal)
print(string.format("Float: %.2f -> Sample: %d", floatVal, sample))
-- Output: Float: 0.50 -> Sample: 16384
```

### `audiosampletouint8(sample)`
Converts an audio sample (signed integer) to an 8-bit unsigned value (0-255). Useful for compatibility with 8-bit audio systems, visualization, or when working with unsigned audio formats.

**Parameters:**
- `sample` (integer, required): Audio sample value to convert
  - Typically ranges from -32768 to 32767 (16-bit signed)
  - Zero (silence) maps to 128 (middle of 8-bit range)

**Returns:**
- `integer`: 8-bit unsigned value (0-255)
  - Value 128 represents silence (zero crossing)
  - Values 0-127 represent negative samples
  - Values 129-255 represent positive samples

**Notes:**
- Conversion formula: `uint8 = (sample >> 8) + 128`
- Zero (silence) maps to 128 (middle of unsigned range)
- Maximum positive sample (32767) maps to 255
- Minimum negative sample (-32768) maps to 0
- Useful for:
  - 8-bit audio processing
  - Compatibility with legacy systems
  - Audio visualization (8-bit color mapping)
  - Compact audio storage
- To convert back to signed sample, use `uint8tosample()`

**Example: Basic Usage:**
```lua
local sample = getaudiosample()
local uint8Val = audiosampletouint8(sample)
print(string.format("Sample: %d -> Uint8: %d", sample, uint8Val))
```

### `uint8tosample(uint8Value)`
Converts an 8-bit unsigned value (0-255) to an audio sample (signed integer). This is the inverse operation of `audiosampletouint8()`.

**Parameters:**
- `uint8Value` (integer, required): 8-bit unsigned value to convert
  - Should be in range 0-255 (will be clamped if outside)
  - Value 128 represents silence (zero crossing)
  - Values 0-127 represent negative samples
  - Values 129-255 represent positive samples

**Returns:**
- `integer`: Audio sample value (typically -32768 to 32767)
  - Clamped to prevent overflow
  - Formula: `sample = (uint8Value - 128) << 8`

**Notes:**
- Converts from 8-bit unsigned range to 16-bit signed integer range
- Input values are clamped to 0-255 before conversion
- Value 128 (middle of range) maps to 0 (silence)
- Maximum value (255) maps to 32512 (close to max positive)
- Minimum value (0) maps to -32768 (max negative)
- Useful for:
  - Converting 8-bit audio to 16-bit samples
  - Processing legacy audio formats
  - Audio synthesis from 8-bit data
- Round-trip conversion may have precision differences due to bit depth reduction

**Example: Basic Usage:**
```lua
local uint8Val = 200  -- Positive sample
local sample = uint8tosample(uint8Val)
print(string.format("Uint8: %d -> Sample: %d", uint8Val, sample))
```

### `normalizeaudiosample(sample, [maxValue])`
Normalizes an audio sample to a specific maximum value range. This is useful for scaling audio samples to different bit depths or volume levels.

**Parameters:**
- `sample` (integer, required): Audio sample value to normalize
  - Typically ranges from -32768 to 32767
  - Can accept values outside this range
- `maxValue` (number, optional, default: 32767): Maximum value for the normalization range
  - Must be positive
  - Determines the output range: -maxValue to +maxValue
  - Common values:
    - `127` for 8-bit signed range
    - `32767` for 16-bit signed range
    - `16383` for 14-bit range
    - Custom values for volume scaling

**Returns:**
- `integer`: Normalized sample value
  - Range: -maxValue to +maxValue
  - Preserves the relative amplitude of the original sample
  - Clamped to prevent overflow

**Notes:**
- Normalizes by first converting to float (-1.0 to 1.0), then scaling to the target range
- Preserves the original sample's relative amplitude and sign
- Useful for:
  - Scaling audio to different bit depths
  - Volume adjustment
  - Audio format conversion
  - Normalizing audio levels
- Formula: `normalized = (sample / 32768.0) * maxValue`

**Example: Basic Usage:**
```lua
local sample = 16384  -- Half amplitude
local normalized8 = normalizeaudiosample(sample, 127)
local normalized16 = normalizeaudiosample(sample, 32767)

print(string.format("Original: %d", sample))
print(string.format("Normalized to 8-bit: %d", normalized8))
print(string.format("Normalized to 16-bit: %d", normalized16))
```

### `monotostereo(monoSample)`
Converts a mono audio sample to stereo format by duplicating the sample to both left and right channels. Useful for converting mono audio sources to stereo output.

**Parameters:**
- `monoSample` (integer, required): Mono audio sample value
  - Single sample value to be duplicated to both channels

**Returns:**
- `table`: Stereo sample table with the following structure:
  - `left` (integer) - Left channel sample (same as input)
  - `right` (integer) - Right channel sample (same as input)
  - Both channels contain identical sample values

**Notes:**
- Simply duplicates the mono sample to both stereo channels
- No panning or spatial processing is applied
- Both channels receive identical values
- Useful for:
  - Converting mono audio to stereo format
  - Ensuring stereo compatibility
  - Audio format conversion
  - Mono source playback through stereo system
- To convert stereo back to mono, use `stereotomono()`

**Example: Basic Usage:**
```lua
local monoSample = 1000
local stereo = monotostereo(monoSample)

print(string.format("Mono: %d -> Stereo: L=%d, R=%d", 
    monoSample, stereo.left, stereo.right))
-- Output: Mono: 1000 -> Stereo: L=1000, R=1000
```

### `stereotomono(leftSample, rightSample)`
Converts stereo audio samples (left and right channels) to mono by averaging the two channels. Useful for downmixing stereo audio to mono or extracting a single channel representation.

**Parameters:**
- `leftSample` (integer, required): Left channel audio sample
  - Typically ranges from -32768 to 32767
- `rightSample` (integer, required): Right channel audio sample
  - Typically ranges from -32768 to 32767

**Returns:**
- `integer`: Mono audio sample (average of left and right)
  - Calculated as: `(leftSample + rightSample) / 2`
  - Preserves overall amplitude while combining channels

**Notes:**
- Averages the left and right channels to create a mono representation
- Simple arithmetic mean: `mono = (left + right) / 2`
- Preserves the overall audio level while combining channels
- Useful for:
  - Downmixing stereo to mono
  - Mono output compatibility
  - Audio analysis (single channel representation)
  - Reducing audio data size
- To convert mono to stereo, use `monotostereo()`

**Example: Basic Usage:**
```lua
local leftSample = 1000
local rightSample = 2000
local mono = stereotomono(leftSample, rightSample)

print(string.format("Stereo: L=%d, R=%d -> Mono: %d", 
    leftSample, rightSample, mono))
-- Output: Stereo: L=1000, R=2000 -> Mono: 1500
```

## See Also

- [Home](Home) - Main wiki page
- [Drawing Functions](Drawing-Functions) - For displaying monitoring data
- [Memory Functions](Memory-Functions) - For memory monitoring
- [State Management Functions](State-Management-Functions) - For save state operations