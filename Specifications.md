## Channels

| | |
|---|---|
| Channels | 8 |
| Per channel | **D** (logic level), **A** (voltage), or both at once |
| Logic threshold | 0 to about 18 V, in one setting for all channels or one per channel. Presets: TTL 1.5 V, 3.3 V CMOS 1.65 V, 5 V CMOS 2.5 V, 1.8 V logic 0.9 V |
| Analog | 12-bit; about ±24.5 V usable (49.1 V full scale) |

## Sample rates

Kitsune records two ways:

- **Stream** sends samples to your PC as they're taken, over USB 3 (about 110 MB/s), so a capture can last as long as your PC's memory allows.
- **Burst** fills the board's own memory at its fastest rates, for a short capture.

| | Stream | Burst |
|---|---|---|
| Digital (all 8 channels together) | up to **83.33 MS/s** | up to **250 MS/s**, 294,912 samples (about 1.2 ms at 250 MS/s) |
| Analog, one channel | up to **62.5 MS/s** | up to **125 MS/s** (about 262 µs) |
| Analog, 2 to 8 channels ("monitoring") | **10 kS/s** shared between them (down to 1 S/s) | n/a |

Digital rates are 250 MHz divided by a whole number (250, 125, 83.33, 62.5, 50 … MS/s); analog rates are 125 MHz divided by a whole number. With analog on, digital runs at up to 62.5 MS/s.

When digital and analog stream together they share the USB link. Digital costs 1 byte per sample (all 8 channels), analog 1.5 bytes per sample. For example, 15.6 MS/s digital plus 62.5 MS/s analog uses 109 MB/s. The line under the **Capture** settings shows how much of the link your settings use, and how long a capture can last.

On a **USB 2** connection the link carries about 40 MB/s, so stream rates are lower; burst rates are unchanged. See [USB 3 and USB 2](Connecting-your-Kitsune#usb-3-and-usb-2).

## Memory on your PC

A capture is held in your PC's memory, up to the budget you choose: **256 MB**, **1 GB**, **3 GB** (default) or **8 GB**. A digital capture uses 1 byte per sample, so 3 GB lasts about 39 seconds at 83.33 MS/s, or about 54 minutes at 1 MS/s.

## Triggers

| | |
|---|---|
| Edge | rising, falling or either, on any channel's logic level; or on a voltage level, on a channel recording only its voltage |
| Pulse width | positive or negative pulse: narrower than, wider than, in range, out of range, or a timeout (fires as soon as a line has been stuck longer than the time you set) |
| Pattern | any combination of channels high, low or don't-care (up to 83.33 MS/s) |
| Scope | edge on the voltage, at a level you set (or drag on screen), positive or negative; also pattern and pulse width; or free run |
| Pre-trigger | in Burst: up to half the burst, recorded from before the trigger |

## Decoders

26 protocols: I²C, SMBus, SPI, UART, 1-Wire, CAN, CAN FD, LIN, FlexRay, Modbus RTU, DMX-512, MIDI, I²S, WS2812, PS/2, HDMI CEC, USB (low and full speed), SWD, JTAG, MDIO, BiSS-C, HDLC, Manchester, HD44780 LCD, Atmel single-wire, and a plain parallel bus.

## Files

| | |
|---|---|
| Kitsune captures | `.kitsune` (open and save) |
| Saleae Logic 2 captures | `.sal` (open) |
| Export | CSV (changes only, or every sample), VCD (GTKWave, PulseView), decoded frames as CSV; the view can be copied as an image |

## Your PC

64-bit Windows 10 or 11, and a USB 3 port. A capture lives in memory, so more RAM means longer captures at high rates.
