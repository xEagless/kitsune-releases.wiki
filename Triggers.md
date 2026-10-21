A **trigger** decides when a capture starts: at the moment something you choose happens. Until then the board waits (the status pill says **Waiting for trigger**, with its dot breathing), as long as it takes. Press **Stop** to give up waiting.

The trigger is detected in hardware at the board's full 250 MHz, whatever sample rate you've chosen, so a trigger can fire on an edge or pulse too short to show in the samples. On the waveforms, the trigger is time **0**, marked with a **T**.

Set it in the **Trigger** section of the settings panel. **Type** is one of:

## Edge

![The Edge trigger](images/triggers/trigger-edge.png)

Starts at a **rising**, **falling** or **either** edge on the **Channel** you choose. This is the default (CH0, rising).

**On a channel with only A on**, an edge trigger becomes an **analog-level trigger**: it fires when that channel's voltage crosses a **Level**, rising or falling. The Level row appears under the channel when you pick one:

![An analog-level trigger and its Level](images/triggers/trigger-level.png)

The level can be anywhere in the analog range, negative too, and is shown in the channel's probe units (see [Probes](Channels-and-logic-levels#probes)). While waiting, the status pill shows it: *CH6, rising edge at 2.50 V*. To ignore noise, the signal must first be about a quarter of a volt on the other side of the level, and stay across it for two samples in a row.

- It works with analog at up to 62.5 MS/s, in Stream and Burst. At 125 MS/s analog, choose a slower rate or turn on the channel's D, which uses its comparator instead.
- In monitoring (2 or more analog channels) there's no analog-level trigger: the capture runs untriggered, and says so.

## Pulse width

![The Pulse width trigger](images/triggers/trigger-pulse-width.png)

Starts on a pulse whose **width** matches a rule: for catching a glitch, a stretched clock, or a line that gets stuck.

| | |
|---|---|
| **Channel** | The channel to watch (its D must be on) |
| **Pulse** | **Positive** (a high pulse, from rising edge to falling edge) or **Negative** (a low pulse) |
| **When it is** | **Narrower** than the width, **Wider**, **In range** (between two widths), **Out of range**, or **Timeout** |
| **Width** | The width, typed with its unit (*1 µs*, *250 ns*…); a second one for In range and Out of range |

- **Narrower, Wider, In range, Out of range** fire when the pulse **ends**: the trigger is at its closing edge.
- **Timeout** fires as soon as a pulse has lasted **longer** than the width, without waiting for it to end. It's for a line that gets stuck: the trigger comes at the opening edge plus the width, even if the pulse never ends.

Widths are measured to about ±4 ns, from about 8–12 ns up to about 4 seconds. A pulse already going on when the capture starts is skipped.

## Pattern

![The Pattern trigger](images/triggers/trigger-pattern.png)

Starts when a combination of channels is true. Click a channel to cycle it through **X** (don't care), **1** (high) and **0** (low).

It fires the moment the pattern **becomes** true. A pattern that's already true when the capture starts fires only after it goes away and comes back.

- At least one channel must be 1 or 0, and those channels need D on (a channel without D reads as low).
- It works at digital rates up to 83.33 MS/s.
- It can't run beside a single analog channel. Monitoring is fine.

## None

Starts recording as soon as you press Capture.

## Pre-trigger

In **Burst**, a capture can also keep what happened just before the trigger: see [Pre-trigger](Capture-settings#pre-trigger).

## With Repeat

With [Repeat](Capture-settings#repeat) on, the board arms the same trigger again after each capture, so you get a fresh triggered capture each time the event happens.

## If a capture won't start

Kitsune checks the trigger before arming, and explains instead of starting a capture that can't work:

| Message | What to do |
|---|---|
| *The trigger is on CH*n*, which is off.* | Turn on D or A for that channel, pick another trigger channel, or set the trigger to None. |
| *Pulse-width triggers are measured on CH*n*'s logic comparator…* | Turn on D for the pulse-width channel (it can stay analog too). |
| *Set the pulse width above zero for the trigger.* | Enter a width for the pulse-width trigger. |
| *For "In range" and "Out of range", the second width must be larger than the first.* | Swap or correct the two widths. |
| *Set at least one channel of the pattern to 1 or 0…* | A pattern of all X matches nothing: click a channel to set it. |
| *A pattern trigger needs at least one digital (D) channel.* | Turn on D for the channels in the pattern. |
| *A pattern trigger can't run beside a single analog channel.* | Turn analog off, or use 2 or more analog channels (monitoring). |
| *Pattern triggers work up to 83.33 MS/s digital.* | Choose a slower digital rate. |
| *An analog-level trigger isn't available at 125 MS/s analog.* | Choose 62.5 MS/s or lower, or turn on the trigger channel's D. |
| *Monitoring untriggered: …* | Monitoring can't trigger on a voltage: turn on D for a channel and trigger on that. |

If the pill stays at **Waiting for trigger**, the event isn't happening, or isn't happening the way the trigger expects. Check the channel, the edge direction and the logic level. Hover over the signal in an untriggered capture (**None**) to see its real levels and widths.
