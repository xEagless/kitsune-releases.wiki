The **Capture** section of the settings panel decides how fast Kitsune samples and how long it records.

| Stream, digital only | Burst, with analog |
|---|---|
| ![The Capture section, streaming](images/capture/capture-stream.png) | ![The Capture section, burst with analog](images/capture/capture-burst-analog.png) |

## Stream or Burst

- **Stream** (default) sends every sample to your PC as it's taken, over USB 3. A capture can be as long as you like, up to your PC's **Memory** budget, at rates the USB link can carry.
- **Burst** fills the board's own memory at its fastest rates, then sends it. Captures are short, but faster.

| | Stream | Burst |
|---|---|---|
| **Digital** (all 8 channels) | up to 83.33 MS/s | up to 250 MS/s |
| **Analog** (one channel) | up to 62.5 MS/s | up to 125 MS/s |
| **Digital and analog together** | must fit the link together (below) | digital up to 62.5 MS/s, analog up to 125 MS/s |
| **How long** | until you stop, or **Memory** fills | see the table below |
| **Pre-trigger** | no | yes |

**How long a burst lasts:**

| | |
|---|---|
| Digital only, at 125 or 250 MS/s | 294,912 samples: 1.18 ms at 250 MS/s, 2.36 ms at 125 MS/s |
| Digital only, at 83.33 MS/s or slower | no limit (it streams as it samples) |
| One analog channel (with or without digital) | about 262 µs, at any analog rate |
| One analog channel and digital, with a pre-trigger | about 63 µs |
| Monitoring (2 or more analog channels) | no limit |

The summary line under the section always says what your settings give: *"burst up to 63.47 µs with the pre-trigger"*.

## Rates

**Digital** and **Analog** set the sample rates. Digital rates are 250 MHz divided by a whole number (250, 125, 83.33, 62.5, 50, 41.67 … MS/s); analog rates are 125 MHz divided by a whole number. A rate shows **Off** when no channel uses it.

**The lists only offer what works with everything else you've set.** In Stream, digital and analog share the USB link, about **110 MB/s**: each digital sample (all 8 channels) takes 1 byte and each analog sample 1.5 bytes. For example:

| Digital | + Analog | = Link |
|---|---|---|
| 83.33 MS/s | | 83.3 MB/s |
| | 62.5 MS/s | 93.8 MB/s |
| 15.63 MS/s | 62.5 MS/s | 109.4 MB/s |
| 62.5 MS/s | 31.25 MS/s | 109.4 MB/s |
| 41.67 MS/s | 41.67 MS/s | 104.2 MB/s |

Pick a faster analog rate and the digital list shortens to what still fits, and the other way round. With analog on, digital never goes above 62.5 MS/s, even in a burst; that's a hardware limit. In monitoring (2 or more analog channels), digital can go to 125 MS/s.

On a **USB 2** connection the link is about 40 MB/s, so stream rates are lower (see [USB 3 and USB 2](Connecting-your-Kitsune#usb-3-and-usb-2)).

**Choosing a rate:** sample at least 4 to 10 times faster than the shortest pulse you care about, and an analog signal at least twice its highest frequency (the summary line shows this "Nyquist" frequency). Faster isn't free: it fills memory sooner.

### The rate hint

After a capture, if a channel's pulses are mostly only one or two samples wide, a hint appears next to the status pill:

![The rate hint](images/capture/rate-hint.png)

Pulses that narrow can be off by a sample, and shorter ones can be missed completely. **Use *x* S/s** picks a rate that gives at least 4 samples across the shortest pulse; capture again to see it. **×** dismisses it.

## Length

- **Record until stopped** (on by default) records until you press **Stop** (or **Space**), or **Memory** fills.
- Off, it records for the **Length after the trigger** you set (any time, typed with its unit: *500 µs*, *2 s*…), then stops by itself. In Burst, a length longer than the burst holds is shortened to fit, and the message after you press Capture says so.

### Repeat

With **Record until stopped** off, **Repeat** arms again after each capture, until you press Stop. Each capture stays on screen at least 0.3 s. It's useful for catching an intermittent event, or watching a signal change over many captures.

The last 20 captures are kept (as far as **Memory** allows), and the arrows at the bottom of the window step back through them (see [Capture history](The-Analyzer#capture-history)). **Save each to** also saves every capture as a `.kitsune` file in a folder you choose, named by date and time (*Capture 2026-10-21 143205.118.kitsune*). Click it again to stop saving.

## Pre-trigger

In **Burst**, **Pre-trigger** also keeps what happened just **before** the trigger: **Off**, **10 ms** (default), **100 ms** or **1 s**. On the time axis it appears at negative times, before the **T**:

![A burst with a pre-trigger](images/triggers/pre-trigger.png)

It's capped at half the burst (so there's as much after the trigger as before), and the message after you press Capture says when that happens. A stream can't pre-trigger: it starts recording at its trigger.

## Memory

**Memory** is how much of your PC's memory one capture may use: **256 MB**, **1 GB**, **3 GB** (default) or **8 GB**. Digital takes 1 byte per sample and analog 2 bytes. The summary line works out how long that lasts: *"3 GB lasts 38.65 s"*.

While recording, a **Memory** gauge at the top left fills up, and turns red past 85 %. When it's full, the capture stops (*"Memory budget (3 GB) full after 38.65 s — capture stopped. Raise Memory to record longer."*). Everything recorded up to then is kept.

Choose a budget your PC can spare: with 16 GB of RAM, 8 GB is a lot to give one capture.

## Glitch filter

**Glitch filter** (below the decoders) hides pulses shorter than the time you pick, from **10 ns** to **1 ms**, on every logic channel, both on the waveforms and for the decoders. Use it for a noisy line (ringing on a long wire, contact bounce) whose glitches confuse a decoder.

It doesn't change the capture: set it back to **Off** to see every pulse again, any time after capturing. The statistics, and the rate hint, always use the capture as recorded. A filter shorter than two samples at the current rate has no effect.

## When something goes wrong

| Message | Meaning |
|---|---|
| *Capture ended early: the device overflowed while sampling. Samples received before that are valid.* | The board couldn't send data fast enough, usually because the PC was busy. Try a slower rate, or close other heavy programs. |
| *Rates adjusted to fit the link budget: …* | The board ran slightly slower than asked, to fit the USB link. |
| *Capture stopped: the device is over temperature. It will capture again once it cools.* | See [Temperature](Connecting-your-Kitsune#temperature). |
| **⚠ *N* dropped** (in the board's panel) | The board had to discard some data; the gaps are marked **data lost** on the waveforms. |
