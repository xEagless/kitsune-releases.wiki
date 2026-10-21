Kitsune has one window with two modes: the **Analyzer** (record a stretch of time, then explore it) and the **Scope** (a live, triggered oscilloscope). This page covers the parts common to both, shown in the Analyzer.

![The Kitsune window, numbered](images/getting-started/window-tour.png)

1. **Kitsune menu**: open, save and export captures, appearance, updates, keyboard shortcuts, the board's light colours and more ([below](#the-kitsune-menu)).
2. **Status pill**: the board's state, with a dot that matches the light on the board ([below](#the-status-pill)). Click it to choose and connect a board.
3. **Analyzer / Scope**: switches between the two modes.
4. **Capture**: starts a capture (**Space**). While recording it becomes **Stop**. In the Scope it's **Single** and **Run / Pause**.
5. **Settings toggle**: shows or hides the settings panel (**Ctrl+I**).
6. **Settings panel**: everything about what to record: channels, logic level, sample rates, length, trigger, decoders. It floats over the waveforms; the pin at its top right docks it beside them instead. **Kitsune menu ▸ Settings panel** puts it on the left or the right.
7. **Waveforms**: one lane per channel. Scroll to zoom, drag to pan, hover to measure.
8. **Data sheet**: the decoded frames of each decoder, one tab each, and a **Statistics** tab (frequency, duty cycle and so on for every channel). Search, export as CSV, and click a row to jump to it on the trace.
9. **Data**: opens or closes the data sheet (**Ctrl+D**), with a frame count for each decoder.
10. **Tools**: two time cursors, markers (**M**), boxes with comments, text labels, and a note saved with the capture. Then **copy the view as an image** (**Ctrl+Shift+C**) and the zoom buttons: **−**, **Fit** (**F**, or double-click the waveforms) and **+**.
11. **Board temperature**: see [Temperature](Connecting-your-Kitsune#temperature).

Next to the Data button, a small note says how the waveforms are being drawn: zoomed out, *"Min/max · N samples per pixel"*. Each pixel then shows the lowest and highest sample it covers, so a one-sample glitch is never hidden however far you zoom out. Zoomed in far enough, it says *"Every sample"*.

## Before your first capture

With no capture open, the Analyzer shows the start screen, with your recent captures as cards once you have some:

![The start screen](images/getting-started/start-screen.png)

You can also drop a capture file onto the window to open it: Kitsune's own `.kitsune` files, or Saleae Logic 2 `.sal` files.

## The status pill

| Pill says | |
|---|---|
| **Not connected** · *Click to choose your Kitsune* | No board connected (*Plug in your Kitsune* when none is found) |
| **Ready** · *model · serial number* | Connected and idle |
| **Waking ADC** · *One moment* | The analog section is powering up for a capture with analog channels (it sleeps between captures to save power) |
| **Waiting for trigger** · *e.g. CH0, rising edge* | Armed, waiting for the trigger. The dot breathes. |
| **Recording** · *time · rates* | Recording |
| **Capture complete** · *its length* | Done |
| **Capture ended early** · *See the note below* | The capture stopped with an error; a message under the pill explains |
| **Too hot to capture** · *Capture resumes below 60 °C* | The board is protecting itself |

| Recording | Done |
|---|---|
| ![Recording](images/getting-started/pill-recording.png) | ![Capture complete](images/getting-started/pill-complete.png) |

While a capture records, a **Memory** gauge appears at the top left showing how much of the capture's memory budget is used. It turns red past 85 %.

Messages appear just below the pill and fade after a few seconds. Warnings (they start with ⚠) stay until you close them.

## The Kitsune menu

![The Kitsune menu](images/getting-started/kitsune-menu.png)

| Item | |
|---|---|
| **Open…** (Ctrl+O) | Open a `.kitsune` capture, or a Saleae Logic 2 `.sal` file. Your recent files are listed under it. |
| **Save** (Ctrl+S), **Save as…** (Ctrl+Shift+S) | Save the capture as a `.kitsune` file, with its markers, drawings, note and settings |
| **Export…** (Ctrl+E) | CSV (only where something changes, or every sample) or VCD (for GTKWave and PulseView) |
| **Appearance** | Dark or light theme; settings panel on the left or right; **Draw D and A in one lane** (a channel recording both shows its logic level over its voltage, in one lane instead of two) |
| **Check for updates…** | See [Updates](Installing-Kitsune#updates) |
| **Keyboard shortcuts…** | Change any shortcut: click its key, press the new one |
| **Light colors…** | The board's light colour for each state, and its brightness |
| **Board stats…** | Your board's running record ([more](Connecting-your-Kitsune#board-stats)) |
| **Replay the tour** | The guided tour from the first launch |
| **Show all tips again** | Brings back notices you turned off with "Don't show this again" |
| **About Kitsune** | Version and credits |

## Keyboard shortcuts

| Key | |
|---|---|
| **Space** | Capture or stop (in the Scope: run or pause) |
| **M** | Add a marker at the mouse pointer |
| **F** | Zoom to fit |
| **=** / **−** | Zoom in / out |
| **Ctrl+O**, **Ctrl+S**, **Ctrl+Shift+S** | Open, save, save as |
| **Ctrl+E** | Export |
| **Ctrl+I** | Show or hide the settings |
| **Ctrl+D** | Show or hide the data sheet |
| **Ctrl+Shift+C** | Copy the view as an image |

All of these can be changed in **Kitsune menu ▸ Keyboard shortcuts…**.

---
Next: **[Your first capture](Your-first-capture)**
