## Plug it in

Connect the Kitsune to a **USB 3 port** with a **USB 3 data cable**. Within a couple of seconds the light on the case turns **green**: the board is ready.

If the light **slowly pulses yellow** instead, the board has power but no data connection. That almost always means the cable is a charge-only cable: swap it for a data cable.

With Kitsune open and the [USB driver](Installing-Kitsune#install-the-usb-driver) installed, the app finds the board and **connects to it by itself** when it's the only Kitsune plugged in. This works at launch and whenever you plug a board in. The status pill at the top of the window then reads **Ready**, with the board's model and serial number:

![The status pill when connected](images/getting-started/pill-ready.png)

## Choosing a board

Click the status pill to open **Your Kitsune**:

| Not connected | Connected |
|---|---|
| ![Your Kitsune, before connecting](images/getting-started/device-menu.png) | ![Your Kitsune, connected](images/getting-started/device-menu-connected.png) |

- **The list** shows every Kitsune plugged in, by serial number (a board on a USB 2 link says so). **Kitsune Simulator** is always there too. It's a virtual board built into the app, handy for trying things out with no hardware. The ↻ button looks for boards again.
- **Connect** / **Disconnect**.
- With **two or more boards** plugged in, Kitsune doesn't guess: pick one and click **Connect**. **Identify** makes the connected board's light blink white for 3 seconds, so you can tell which is which.
- A board you disconnect by hand stays disconnected until you unplug it or restart Kitsune. It won't reconnect behind your back.

Once connected, the panel shows the board's details and a live readout from it:

`KITSUNE · SN 6381C54B4CC57F4F · FW 0.1`
`83.3 MS/s digital   0 S/s analog   83.3 MB/s USB   fifo 2%   die 34.1 °C`

That's the rates and USB traffic of the capture in progress, how full the board's buffer is (it should stay low), and the chip temperature. If the board ever had to drop data, a **⚠ N dropped** warning appears here too.

## The status light

The light on the case and the dot in the status pill always show the same state:

| Light | Meaning |
|---|---|
| **Green** | Ready |
| **Amber, breathing** | Waiting for the trigger |
| **Blue** | Recording |
| **Red** | The last capture ended with an error, or the board is too hot to capture (see below). Clears on the next capture. |
| **Yellow, slowly breathing** | Powered, but no USB data link: use a data cable, or another port |
| **White, blinking fast** | Identify (3 seconds) |
| **Red, blinking fast** | The board found a hardware fault when it started: unplug it and plug it back in |

You can change the colours of the first four, and the brightness: **Kitsune menu ▸ Light colors…**. The board remembers them, even through firmware updates.

## USB 3 and USB 2

Kitsune streams up to about 110 MB/s, which needs USB 3. On a USB 2 connection (a USB 2-only port, a USB 2 cable or hub, or a USB-C plug that didn't seat fully) it still works, at about 40 MB/s, and Kitsune lowers its sample rates to fit. When that happens it tells you, with these steps to get back to USB 3:

1. Unplug the cable and plug it back in.
2. Use a USB 3 port on your computer, not a USB 2-only port. USB 3 ports are often blue or marked SS.
3. Flip the orientation of the USB-C plug.
4. Make sure you're using a true USB 3.0 cable, not a USB 2.0 one.

While it's on USB 2, the board's panel says *"Connected at USB 2 speeds: sample rates have been lowered to fit"*. Burst captures, which are held in the board's own memory, still run at full speed. (If you tick **Don't show this again** and later want the notice back: **Kitsune menu ▸ Show all tips again**.)

## Temperature

The board's temperature is shown at the bottom right of the window (**Board 34 °C**). Above **65 °C** it stops capturing to protect itself and its light turns red; it can capture again once it cools to **60 °C**. In normal use it stays well below that.

## Unplugging, and your PC sleeping

- Unplugging the board mid-capture keeps everything recorded up to that point. Plug it back in and Kitsune reconnects.
- If your PC goes to sleep, Kitsune stops any capture cleanly first. When the PC wakes it reconnects to the same board by itself (*"Reconnected to your Kitsune."*).

## Board stats

**Kitsune menu ▸ Board stats…** shows a running record for your board: when you first connected it, how long it's been connected, how many captures and how much data it has recorded, its warmest temperature, and a temperature graph of the last hour.

---
Next: **[The Kitsune window](The-Kitsune-window)**
