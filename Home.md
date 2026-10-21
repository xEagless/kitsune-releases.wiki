**Kitsune** is an 8-channel mixed-signal logic analyzer and oscilloscope in one small USB 3 box. Every channel can record its logic level, its voltage, or both, so you see the protocol and the analog signal behind it side by side.

This wiki explains what each part of the Kitsune app does and how to get good results from it. It's written for engineers who already know what a logic analyzer is and want to know how Kitsune does things.

![The Analyzer with an I²C transaction decoded](images/getting-started/first-capture-decoded.png)

## Start here

1. **[Installing Kitsune](Installing-Kitsune)**: the app, the USB driver, and updates.
2. **[Connecting your Kitsune](Connecting-your-Kitsune)**: plugging in, the status light, USB 3 vs USB 2.
3. **[The Kitsune window](The-Kitsune-window)**: a tour of the screen.
4. **[Your first capture](Your-first-capture)**: from plugging in to a decoded bus in a few minutes.

## Using Kitsune

- **[The Analyzer](The-Analyzer)**: moving around, measuring, cursors, markers, the decoded data and statistics.
- **[Channels and logic levels](Channels-and-logic-levels)**: D and A, names, probes, logic levels, setups and Auto setup.
- **[Capture settings](Capture-settings)**: Stream and Burst, sample rates, length, Repeat, pre-trigger, memory.
- **[Triggers](Triggers)**: edge, voltage level, pulse width and pattern.

## At a glance

| | |
|---|---|
| Channels | 8, each digital, analog or both |
| Digital | up to 250 MS/s in a burst, 83.33 MS/s streaming for as long as you like |
| Analog | 12-bit, up to 125 MS/s in a burst, 62.5 MS/s streaming (one channel); 2 to 8 channels at a shared 10 kS/s |
| Input range | about ±24.5 V on analog; logic threshold adjustable from 0 to 18 V |
| Triggers | edge, pulse width, pattern, and voltage level on the Scope |
| Decoders | I²C, SPI, UART, CAN, LIN and more than 20 other protocols |

The full numbers are on the **[Specifications](Specifications)** page.

## Download

The latest version is always on the **[Releases page](https://github.com/xEagless/kitsune-releases/releases/latest)**. Download `Kitsune-win-Setup.exe` and see [Installing Kitsune](Installing-Kitsune). Once installed, Kitsune keeps itself, and your board's firmware, up to date.
