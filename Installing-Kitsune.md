Kitsune runs on 64-bit Windows 10 and Windows 11. The installer includes everything it needs (there's nothing else to install first), plus the USB driver for the board.

## Install the app

1. Download **`Kitsune-win-Setup.exe`** from the [latest release](https://github.com/xEagless/kitsune-releases/releases/latest).
2. Run it. It installs Kitsune for your Windows user account (no administrator rights needed), adds it to the Start menu and the desktop, and starts it.

> **"Windows protected your PC"**: during the beta the installer isn't signed yet, so Windows SmartScreen warns about it the first time. Click **More info**, then **Run anyway**.

Kitsune installs into `%LocalAppData%\Kitsune`. Your settings are kept separately, in `%AppData%\Kitsune`.

There's also **`Kitsune-win-Portable.zip`** on each release, for running Kitsune from a folder of your choice (a USB stick, a lab PC) without installing: unzip it and run the program inside.

## Install the USB driver

The board talks to your PC through an FTDI USB 3 chip, which needs FTDI's driver. The driver comes with Kitsune; you only have to approve it once on each PC.

When Kitsune starts on a PC without the driver, it offers to install it:

![The "USB driver for your Kitsune" card](images/getting-started/usb-driver-card.png)

1. Click **Install**. Windows asks for permission (a User Account Control prompt): click **Yes**.
2. Kitsune says *"Driver installed. If your Kitsune is plugged in, unplug it and plug it back in."*

If you click **Later**, or decline the Windows prompt, nothing changes: Kitsune offers again the next time it starts. If the driver is already on the PC (for example from another FTDI USB 3 product), the card never appears.

## Updates

Kitsune checks for a new version a few seconds after it starts. When there is one, a card says **"Kitsune *x* is available"**:

- **Update now** downloads only what changed and restarts Kitsune into the new version (about a minute at most). Any capture or Scope run is stopped first.
- **Later** leaves it until the next start.

You can also check at any time: **Kitsune menu ▸ Check for updates…** (the Kitsune menu is the fox logo at the top left).

### Board firmware updates

Each version of the app carries the matching firmware for the board. When you connect a board whose firmware is older, Kitsune offers to update it (**Update firmware** card ▸ **Update now**). It takes a few seconds:

1. *"Writing the new firmware to your Kitsune…"*
2. *"Restarting your Kitsune with the new firmware…"*
3. *"Done. Your Kitsune is running firmware *x* (it had *y*)."*

Keep the cable plugged in while it runs. The update is safe to interrupt anyway. The board keeps its previous firmware alongside the new one, and only switches for good once the new firmware has started and talked to the app. If anything goes wrong (the cable comes out, the new firmware doesn't start), the board goes back to its previous firmware by itself within about 15 seconds.

## Uninstall

**Windows Settings ▸ Apps ▸ Installed apps ▸ Kitsune ▸ Uninstall.** This removes the app; your settings in `%AppData%\Kitsune` and your saved captures stay. The USB driver also stays, since other FTDI devices may use it.

---
Next: **[Connecting your Kitsune](Connecting-your-Kitsune)**
