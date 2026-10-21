The **Analyzer** records a stretch of time, then lets you explore it: zoom from the whole capture down to single samples, measure anything by hovering over it, mark and annotate it, and decode the protocols in it. (For a live, triggered view of a signal, use the [Scope](The-Kitsune-window).)

## Moving around

| | |
|---|---|
| **Scroll** | Zoom in or out around the mouse pointer |
| **Shift+scroll** | Scroll left and right |
| **Drag** | Pan (the waveform follows the pointer exactly) |
| **Double-click** or **F** | Fit the whole capture in view |
| **=** / **−**, or the **+** / **−** buttons | Zoom in or out around the middle |

You can zoom in until one sample is 64 pixels wide, and out to a little more than the whole capture.

While a capture is recording, the view follows it as it grows. If you move the view, a **Follow live** button appears at the bottom right to go back.

**The time axis** counts from the **trigger**: the trigger is at 0, and anything recorded before it is negative. (Without a trigger, 0 is the first sample.) To keep the numbers short, the first tick on the left shows the full time and the others show the offset from it: *21.9 ms, +10 µs, +20 µs…* The trigger itself is marked with a **T** flag and a dashed line.

**How it's drawn.** Zoomed out, a pixel can cover thousands of samples. Kitsune then draws the lowest and highest of them, so a pulse one sample wide is never hidden however far you zoom out. A stretch of fast toggling shows as a solid band. The note next to the **Data** button says which: *"Min/max · 1,063 samples per pixel"*, or *"Every sample"* once you're zoomed in that far. Zoomed in further still, each sample gets a dot.

If the board ever had to drop data during a capture (see [Capture settings](Capture-settings)), the gap is shaded across every lane and labelled **data lost**, never silently joined up.

## Lanes

Each channel that's on gets a lane, in channel order, labelled with its name. Drag the line between two lanes to make one taller; the others share the rest of the space.

- **Logic lanes** (D) show high and low.
- **Voltage lanes** (A) are scaled to fit what that channel recorded, from its lowest to its highest voltage, with a little margin.
- A channel recording **both** gets two lanes, *Volts* and *Logic*:

![A channel recording both, as two lanes](images/analyzer/both-two-lanes.png)

  To save space, draw the logic level over the voltage in one lane: **Kitsune menu ▸ Draw D and A in one lane** (or right-click a channel ▸ *Show D and A as one lane*):

![The same channel as one lane](images/analyzer/both-one-lane.png)

**Right-click the waveforms** for: *Add marker here*, *Draw a box*, *Add a label here*, *Show cursors*. To compare two signals directly, use *Draw CH*x* on CH*y*'s lane*, which overlays one channel on another's lane (*Give CH*x* its own lane* undoes it).

## Hover to measure

Point at any signal and Kitsune measures it, both in a card next to the pointer and drawn on the signal itself. The dashed line snaps to the nearest sample, and every other lane shows its level or voltage at that moment.

![Hovering an I²C clock](images/analyzer/hover-digital.png)

**On a logic lane:**

| | |
|---|---|
| **Time** | Where you are, from the trigger |
| **Level** | High or Low |
| **Width** | The width of the pulse you're on |
| **Period**, **Freq** | Averaged over up to 16 cycles around the pointer, so they don't jump by one sample from cycle to cycle |
| **Duty** | The high fraction of that cycle |

**On a voltage lane:**

![Hovering a sine wave](images/analyzer/hover-analog.png)

| | |
|---|---|
| **Value** | The voltage under the pointer |
| **Pk-pk**, **Min/Max** | Over the cycle you're on (for a signal that doesn't repeat, over the stretch around the pointer) |
| **→ rise**, **→ peak** or **→ trough** | The time to the next crossing or extreme. Near the middle of the swing, Kitsune measures from crossing to crossing; near a crest or trough, from peak to peak. |
| **Period**, **Freq** | (flat signals have none) |

With markers on the capture, the card also shows **From M*n***, the time from the nearest marker.

## Tools

The buttons at the bottom right, left to right: cursors, marker, box, label, note.

### Cursors

Two time cursors, **T1** and **T2**, for measuring between any two points. Click the cursors button and they appear a third and two thirds of the way across. Drag either one to move it. The readout at the top right gives both times, **ΔT** between them, and **1/ΔT** as a frequency. Click the button again (or right-click ▸ *Hide cursors*) to remove them.

![The two cursors and their readout](images/analyzer/cursors.png)

### Markers, boxes and labels

![Markers, a box and a label](images/analyzer/markers-and-drawings.png)

- **Markers** (M1, M2…) flag moments in the capture: press **M** to drop one at the mouse pointer, or click the marker button, then click. The gap between two neighbouring markers is shown under the time axis. Drag a marker to move it. Right-click it to add a note (*Add a note to M1…*). Remove one by double-clicking it, pointing at it and pressing **Delete**, or right-clicking.
- **Boxes** highlight part of the capture across one or more lanes: click the box button, drag across what you want, and type a comment (or leave it empty). Its width is shown at the top.
- **Labels** put a note on one lane at one moment: click the label button, click the lane, and type.

Drag a box or label to move it. Double-click it to edit the text, or point at it and press **Delete**. **Esc** cancels a tool you've picked but not used yet. In a text box, **Enter** keeps the text and **Esc** cancels.

### Note

The note button opens a text box for the capture as a whole: what was connected, what you were looking for, what you found. A dot on the button shows when a capture has a note.

Markers, boxes, labels, the cursors and the note are all saved with the capture (**Ctrl+S**).

## The data sheet

**Data** at the bottom left (**Ctrl+D**) opens the data sheet, with one tab for each decoder and a **Statistics** tab. Like the settings panel, it floats over the waveforms, and its pin docks it instead.

### Decoded frames

![Decoded frames](images/analyzer/data-sheet.png)

One row per frame: **Time** (from the trigger), **Address**, **Data**, **Text** (the bytes as text, with · for anything unprintable) and **Status** (ACK, NACK or Error, with NACK and errors in red). **Click a row** to jump to that frame: the waveforms zoom to it and centre it.

**Search frames** filters the list as you type. It matches an address, a data byte, *ACK*, part of the text or a time:

![Searching for NACK](images/analyzer/data-sheet-search.png)

To find a **run of bytes**, type them in hex (*03 21 1F*, with or without *0x*) or as quoted text (*"OK"*). This finds the sequence even when it's split across several frames, and the note beside the box says how many times. **Enter** jumps to the first match.

**Export…** saves the frames shown (the search applied) as a CSV file.

### Statistics

![The Statistics tab](images/analyzer/statistics.png)

One row per channel, over the **whole capture**:
- **Logic channels:** average frequency, duty cycle and the number of edges.
- **Voltage channels:** minimum, maximum, peak to peak and mean.

Statistics always use the capture as recorded, even when the glitch filter (see [Capture settings](Capture-settings#glitch-filter)) is hiding short pulses on the waveforms.

## Copying the view

**Copy the view as an image** (the button beside the zoom controls, or **Ctrl+Shift+C**) copies the waveforms as you see them, with the time axis, labels, cursors, markers and drawings, but without the floating panels. Paste it into a document, a chat or a bug report.

## Capture history

With **Repeat** on (see [Capture settings](Capture-settings#repeat)), Kitsune keeps the last 20 captures, as far as **Memory** allows. Step back and forth through them with the **<** and **>** arrows at the bottom (*Capture 3 of 10*). Decoders and statistics follow the capture you're looking at.
