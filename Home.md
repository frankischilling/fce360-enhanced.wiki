# FCE360 Enhanced - Lua Scripting API

Welcome to the FCE360 Enhanced Lua Scripting API documentation! This wiki provides comprehensive documentation for all Lua API functions available in FCE360 Enhanced.

FCE360 Enhanced includes full Lua 5.1 scripting support for custom overlays, automation, and game enhancements.

## Quick Start

1. **Create the Lua directory** in your game folder (same location as `fceux.xex`)
2. **Place your scripts** in the `lua\` folder as `.lua` files
3. **Scripts auto-load** when a game starts - no manual loading required!

See [Setup](Setup) for detailed instructions.

## Documentation Pages

### Getting Started
- **[Setup](Setup)** - How to set up Lua scripting
- **[Technical Details](Technical-Details)** - Lua version, update frequency, rendering details, script timing (`setscriptinterval()`, `getscriptinterval()`)
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

### API Reference

#### Drawing Functions
- **[Drawing Functions](Drawing-Functions)** - Text, shapes, images, and graphics primitives
  - Text rendering: `drawtext()`, `drawtextwh()`, `drawtextscaled()`, `drawtextrotated()`
  - Shapes: `drawrect()`, `fillrect()`, `drawcircle()`, `fillcircle()`, `drawtriangle()`, etc.
  - Images: `drawimage()`, `drawimageindexed()`, `drawtile()`, `drawchrtile()`
  - Screen operations: `clearscreen()`, `fillscreen()`, `screenshot()`
  - Drawing modes: `setdrawmode()`, `setclipregion()`, `setdrawcolor()`

#### Memory Functions
- **[Memory Reading Functions](Memory-Functions#memory-reading-functions)** - Read and scan memory
  - `readbyte()`, `readword()`, `readbytes()`, `readram()`
  - `scanbyte()`, `scanword()`, `scanbytes()`, `findpattern()`
  - `watchbyte()`, `getmemorysnapshot()`, `getmemorytype()`, `ismemorywritable()`
- **[Memory Writing Functions](Memory-Functions#memory-writing-functions)** - Modify memory
  - `writebyte()`, `writeword()`, `writebytes()`, `writeprg()`
  - `fillbytes()`, `copybytes()`, `comparebytes()`
  - `backupbytes()`, `restorebytes()`
  - Bit operations: `setbit()`, `clearbit()`, `togglebit()`, `testbit()`

#### Audio Functions
- **[Audio Functions](Audio-Functions)** - Audio analysis and processing
  - Channel-specific: `getaudiochannel()`, `getaudiochannelsample()`, `getaudiochannelfft()`
  - Mixed audio: `getaudiosample()`, `getaudiobuffer()`, `getaudiofft()`
  - Filtering: `setaudiofilter()`, `getaudiofilter()`, `getaudiofiltered()`
  - Format conversion: `audiosampletofloat()`, `floattosample()`, `monotostereo()`, etc.

#### File I/O Functions
- **[File I/O Functions](File-IO-Functions)** - File and directory management
  - Reading: `readfile()`
  - Writing: `writefile()`
  - File info: `fileexists()`, `listfiles()`, `listdir()`
  - Directory management: `mkdir()`, `rmdir()`, `rmfile()`

#### Input Functions
- **[Input Functions](Input-Functions)** - Controller input and manipulation
  - Reading: `getjoypad()`, `isbuttonpressed()`, `isxboxbuttonpressed()`
  - Writing: `setjoypad()`, `clearjoypad()`, `pressbutton()`, `releasebutton()`
  - Utilities: `getbuttonname()`, `getbuttonmask()`, `gethardwarejoypad()`
- **[Input Recording Functions](Input-Recording-Functions)** - Capture and replay controller input (`startinputrecording()`, `stopinputrecording()`, `playinputrecording()`)
  - Recording utilities integrate with `gethardwarejoypad()` for toggles and `setjoypad()` for scripted overrides

#### State Management Functions
- **[State Management Functions](State-Management-Functions)** - Save and load game states
  - Slot-based: `savestate()`, `loadstate()`, `hasstate()`
  - File-based: `savestatefile()`, `loadstatefile()`

#### Monitoring Functions
- **[Monitoring Functions](Monitoring-Functions)** - Performance and timing
  - FPS: `getfps()`
  - Frame info: `getframecount()`, `getframecycles()`, `getelapsedtime()`, `getelapsedframes()`
  - Timing: `gettime()`, `gettimedelta()`, `sleepframes()`
  - Screen info: `getscreenwidth()`, `getscreenheight()`, `getscreensize()`
  - Audio status: `getaudioenabled()`

#### ROM Information Functions
- **[ROM Information Functions](ROM-Info-Functions)** - Game and cartridge information
  - ROM info: `getromname()`, `getromsize()`, `getprgsize()`, `getchrsize()`
  - Mapper: `getmapper()`, `getmapperstring()`
  - Features: `hasbattery()`
  - Emulation state: `isframeadvancing()`, `isrewinding()`, `isfastforwarding()`
  - Game Genie: `getgamegeniecode()`, `decodegamegenie()`

#### Color and Palette Functions
- **[Color Functions](Color-Functions)** - Color manipulation and palette
  - Palette: `getpalettecolor()`, `setpalettecolor()`, `getnescolor()`
  - Color utilities: `getcolorrgb()`, `blendcolors()`

### Callbacks and Scripting
- **[Callbacks](Callbacks)** - Required and optional callback functions
  - `script()` - Required main callback (formerly `gui()`)
  - `joypad()` - Optional input modification callback
  - `onaudiochannelchange()` - Optional audio event callback
  - `beforeframe()` - Optional pre-frame callback

### Examples and Reference
- **[Complete Examples](Examples)** - Working example scripts
- **[Palette Reference](Palette-Reference)** - Complete NES palette color reference
- **[Script Loading Behavior](Technical-Details#script-loading-behavior)** - How scripts are loaded

## Search Paths

Scripts are automatically searched in these locations (in order):
- `hdd1:\fce360-enhanced\lua\` (recommended - user-writable)
- `game:\lua\` (game folder - may be read-only in packages)
- `usb0:\lua\` (USB storage)

## Quick Example

```lua
function script()
    -- Draw FPS counter
    local fps = getfps()
    drawtext(4, 4, string.format("FPS: %.1f", fps), 0x39)
    
    -- Draw a status message
    drawtext(4, 12, "Lua Active", 0x20)
end
```

## Need Help?

- Check the [Troubleshooting](Troubleshooting) page for common issues
- Review [Complete Examples](Examples) for working code samples
- See [Technical Details](Technical-Details) for implementation specifics