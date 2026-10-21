The **Channels** section, at the top of the settings panel, decides what Kitsune records from each of its 8 inputs.

![The Channels section](images/getting-started/settings-channels.png)

## D and A

Each input has two independent paths, and each channel row has a switch for each:

- **D: the logic level.** A fast comparator decides, every sample, whether the input is above or below the **logic level** (below). All 8 channels' D samples are recorded together, so turning on more D channels costs nothing in speed or memory.
- **A: the voltage.** A 12-bit analog-to-digital converter records the voltage itself, from about −24.5 V to +24.5 V.

Turn on **D**, **A**, **both** (for example, to decode a bus and see its signal quality at the same time), or neither (the channel is off and gets no lane). The header shows how many channels are on (*4 of 8 on*).

The Kitsune has **one** analog converter, which is what sets the analog rules:

- **One A channel** records at full speed: up to 62.5 MS/s while streaming, 125 MS/s in a burst.
- **Two or more A channels** switch to **monitoring**: the converter takes turns between them, at a total of up to **10 kS/s** shared between them (8 channels at 10 kS/s get 1,250 samples per second each, each the average of 16 readings). That's meant for slow signals: supply rails, temperatures, battery voltage. The first time you turn on a second A channel, Kitsune explains this and offers to undo it:

![The monitoring notice](images/channels/monitoring-window.png)

In monitoring, the **Analog** rate setting becomes the shared total (10 kS/s down to 1 S/s). Monitoring can't trigger on a voltage level, but digital triggers work as usual. The [Scope](The-Kitsune-window) always shows a single analog channel.

## Names

**Double-click a channel's name** to rename it (or right-click ▸ **Rename**). Type the new name and press Enter; an empty name goes back to *CH*n**. A renamed channel shows its *CH*n** number beside the name.

Names appear on the lanes, in the decoders and statistics, in the logic level list, and in VCD exports. They're kept with your settings, in setups (below), and in saved `.kitsune` captures, so a capture opened on another PC shows the names it was taken with.

## The right-click menu

![A channel's right-click menu](images/channels/channel-menu.png)

| | |
|---|---|
| **Rename** | As above |
| **Record the logic level (D)**, **Record the voltage (A)** | The same as the D and A switches |
| **Probe** | What's connected to the input (below) |
| **Show D and A as one lane** | For channels recording both: draw the logic level over the voltage in one lane, instead of two lanes. (This applies to all channels; it's also in the Kitsune menu.) |

### Probes

If a channel's input goes through a probe or a sensor, tell Kitsune and it shows readings in that probe's units:

| Probe | Reads |
|---|---|
| **1×** (default) | volts, as measured |
| **10×**, **100×** | volts × 10, × 100 (a divider probe) |
| **1 V/A**, **100 mV/A**, **10 mV/A** | amperes (a current probe or a shunt amplifier: 100 mV/A reads 10 A per volt) |

The probe applies to that channel's voltage readings everywhere: the hover readout, the statistics, the Scope's scale, and CSV and VCD exports. It doesn't change the logic level, which is always set in volts at the Kitsune's own input.

## Activity

While connected, the coloured square beside each channel's name **glows** when that input is toggling. Point at it to see *"Signal: toggling"*, *"steady high"* or *"steady low"*. It works for every channel, whether or not it's being recorded, so it's a quick wiring check before you capture.

It's a sign of life, not a measurement: a rare, very short pulse can be missed. It compares against the logic level last sent to the board, which is the 1.65 V default until your first capture.

## Logic level

**Logic level** is the voltage at which a D channel switches between low and high. Set it to about half your circuit's supply voltage. Click the row to open it:

| All channels | Per channel |
|---|---|
| ![Logic level, one for all channels](images/channels/logic-level.png) | ![Logic level, per channel](images/channels/logic-level-per-channel.png) |

- **Presets:** **TTL (1.5 V)**, **3.3 V CMOS (1.65 V)** (the default), **5 V CMOS (2.5 V)**, **1.8 V (0.9 V)**.
- **Any level** from 0 to about **18.3 V**, with the slider or by typing (in V or mV), in steps of about 5 mV.
- **Per channel** gives each channel its own level, for a board with mixed logic (a 1.8 V sensor on a 3.3 V bus, a 5 V line on a 3.3 V system). Rows for channels without D on are greyed out.

The level is sent to the board when a capture starts.

A channel with only A on has no comparator, so the logic level doesn't apply to it. To trigger on its voltage, see the **Level** of an [analog-level trigger](Triggers#edge).

## Setups

**Setups** (top of the section) applies a ready-made configuration in one click, or saves yours for next time.

![Setups](images/channels/setups.png)

| Built-in setup | Channels | Rate | Decoder |
|---|---|---|---|
| **I²C** | SCL CH0, SDA CH1 | 10 MS/s | I²C |
| **SPI** | SCK CH0, MOSI CH1, MISO CH2, CS CH3 | 25 MS/s | SPI |
| **UART** | RX CH0 | 10 MS/s | UART, 115,200 baud 8N1 |
| **UART, both directions** | TX CH0, RX CH1 | 10 MS/s | UART on each, 115,200 baud 8N1 |

A built-in setup turns D on for its channels and off for all others, turns A off everywhere, names the channels, sets the logic level to 1.65 V, and **replaces** the decoders with its own.

**Your own:** type a name under *Save these settings as…* and click **Save**. A setup keeps each channel's D, A, name, logic level and probe, the digital and analog rates, and the decoders (not the trigger). Saving with an existing name replaces that setup; the × removes one of yours.

## Auto setup

**Auto setup** looks at whatever is connected and suggests settings for it. It's handy when you've clipped onto an unfamiliar board.

1. *"Measuring the voltage on each input…"* (about 0.7 s): it finds each input's high level.
2. *"Watching the inputs toggle…"* (about 0.4 s): it records every input, at the logic level that suits the highest voltage it found.
3. *"Working out what they are…"*: which inputs are active, how fast they toggle, and what protocols they carry.

![Auto setup's suggestions](images/channels/auto-setup.png)

It suggests:
- **Signals:** the inputs that toggle.
- **Logic level:** 5 V CMOS, 3.3 V CMOS or 1.8 V, from the highest voltage seen.
- **Digital rate:** about 5 samples across the shortest real pulse.
- **Decode:** the protocols it recognises, with their channels and settings. It recognises I²C, SPI (including which clock edge), PS/2, 1-Wire, WS2812, DMX-512, CAN (at the usual bit rates), MIDI and UART (at standard baud rates).

Auto setup is cautious: a protocol it isn't sure of isn't suggested (a wrong decoder is worse than none).

**Apply** turns D on for the active inputs and off for the rest, sets the logic level and rate, and **adds** the decoders it found, keeping the ones you had. **Not now** changes nothing. The capture on screen isn't touched either way.

Auto setup needs a connected board, and runs in the Analyzer when no capture is running.
