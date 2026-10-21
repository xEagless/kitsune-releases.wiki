This walks through a first capture of a real bus: an I²C bus on CH0/CH1, plus a PWM output and a UART line. The screenshots come from the built-in simulator (**Kitsune Simulator** in the board list), which makes those same signals, so you can follow along with no hardware.

## 1. Connect

Plug in the board and wait for the status pill to say **Ready** ([Connecting your Kitsune](Connecting-your-Kitsune)). Connect your circuit's ground to the Kitsune's ground, and each signal to a channel input.

## 2. Choose the channels

![The Channels section](images/getting-started/settings-channels.png)

Each channel has two switches:

- **D** records its **logic level**: high or low, compared against the logic level below. Cheap: all 8 channels at once at full speed.
- **A** records its **voltage**, 12-bit. One analog channel records at up to 62.5 MS/s; with two or more, they take turns at a shared 10 kS/s ("monitoring", for slow signals like supply rails).

Turn on **D** for the channels you've connected and turn the rest off. Fewer channels doesn't make a capture faster, but it keeps the screen tidy.

**Double-click a channel's name** to rename it (here *SCL*, *SDA*, *PWM*, *UART*); the name is used everywhere, including the decoders. **Setups**, at the top of the section, has ready-made channel setups for I²C, SPI and UART, and saves your own.

> **Tip:** the coloured square beside each name glows while that input is toggling, even before you capture. It's a quick way to check your wiring.

## 3. Set the logic level

**Logic level** is the voltage at which a D channel switches between low and high. Pick the preset that matches your circuit: **3.3 V CMOS (1.65 V)** is the default, and there are **TTL**, **5 V CMOS** and **1.8 V** presets, or set any level from 0 to about 18 V. You can also set a different level per channel.

## 4. Set the rate and length

Under **Capture**:

- **Stream** records for as long as you like, at rates the USB link can carry: up to 83.33 MS/s digital. **Burst** records faster (up to 250 MS/s) for a short capture held in the board's own memory.
- **Digital** is the sample rate. Use at least 4 to 10 samples per shortest pulse you care about: for a 400 kHz I²C bus, 10 MS/s or more is plenty. (If a capture comes back with pulses only a sample or two wide, Kitsune suggests a faster rate.)
- **Record until stopped**: on, it records until you press Stop (or the memory budget fills). Off, it records the **Length after the trigger** you set, then stops by itself. We use 20 ms here.
- **Memory**: how much of your PC's memory one capture may use. The line under the section tells you how long that lasts at the current rate.

## 5. Set the trigger

**Trigger** decides when the capture starts. The default, **Edge** on CH0, rising, starts recording at the first rising edge on CH0. Pick **None** to start right away. There are also pulse-width and pattern triggers, covered on their own page.

## 6. Capture

Press **Capture** (or **Space**). The pill shows **Waiting for trigger** until the trigger comes, then **Recording**, then **Capture complete**:

| | |
|---|---|
| ![Recording](images/getting-started/pill-recording.png) | ![Capture complete](images/getting-started/pill-complete.png) |

![The capture, zoomed out](images/getting-started/first-capture.png)

## 7. Look around

- **Scroll** to zoom in and out around the mouse pointer. **Shift+scroll** or **drag** to pan. **F** or **double-click** fits the whole capture.
- **Hover** over a trace to measure it: Kitsune draws the pulse width, period, frequency and duty cycle right on the signal.
- Drag the line between two lanes to make one taller.

## 8. Decode

Under **Decode**, click **Add decoder** and pick **I²C**. It takes the first two channels that are on for SCL and SDA. Click the decoder to change its channels or settings. Add a **UART** decoder too and set its channel to CH3.

Decoders label the frames right on the trace, and list them in the **data sheet** (**Data** at the bottom left, or **Ctrl+D**). Click a frame in the list to jump to it:

![The I²C transaction, decoded](images/getting-started/first-capture-decoded.png)

Decoders run again on every capture, so set them up once and keep capturing.

## 9. Save

**Ctrl+S** saves everything as a `.kitsune` file: the capture, your markers, drawings and note, and the settings it was taken with. It opens again on any PC with Kitsune, with or without a board. **Ctrl+E** exports CSV or VCD for other tools.
