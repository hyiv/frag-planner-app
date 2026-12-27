# FRAGO

FRAGO is an AWACS console and mission planner for DCS World. Plan a target, get in the jet and fly. FRAGO runs the recon aircraft while you are in the cockpit.

![A drone searching an area](img/isr.png)

## What it does

- Opens a DCS mission (`.miz`) or track file (`.trk`) and shows it on an E-3 style console
- Builds an F-15E sortie: route, targets, loadout, fuzes, briefing, kneeboard and data cartridge
- Sends recon aircraft to look at areas and targets, with camera and radar pictures
- Lets the AWACS run those aircraft on its own while you fly
- Shows a debrief with your weapons, your targets and recon pictures of the result

![Loadout window](img/loadout.png)
![Debrief](img/debrief.png)

## Install

1. Download **FRAGO Setup** from the [latest release](https://github.com/hyiv/frag-planner-app/releases/latest).
2. Run it. The installer is not signed, so Windows may show "Windows protected your PC". Click **More info**, then **Run anyway**.
3. FRAGO tells you when an update is out. Click **UPDATE** at the top right.

FRAGO needs 64-bit Windows and an internet connection for the maps.

## First sortie

1. Click **Csl Setup...**, then **Load...**, and open a `.miz` or `.trk` file. For a multiplayer server, use a track you recorded there. DCS saves them in `Saved Games\DCS\Tracks\Multiplayer`.
2. Right-click a target on the map to build a sortie or send a recon aircraft.
3. The first time you task a recon aircraft, FRAGO asks to install its DCS link. Restart the mission once after that.
4. Fly. When you are back, click **Complete** to open the debrief. Older sorties are in the **ESM** window, under **Sorties**.

## The DCS link

The link adds one line to `Saved Games\DCS\Scripts\Export.lua` and a file named `FragoISR.lua` next to it. Your old file is kept as `Export.lua.frago-bak`.

It reads the list of units DCS exports on your computer. That list includes units nobody has found yet. FRAGO hides those until a sensor sees them.

**On multiplayer servers, ask the staff before you use the link.** Servers have different rules on exports, and some turn them off.

To remove the link, delete the line with `FragoISR` from `Export.lua`, then delete `FragoISR.lua`.

## Report a bug

Open a [bug report](https://github.com/hyiv/frag-planner-app/issues/new/choose). Say what you did, what happened, and which version you have.

## Credits

See [CREDITS.txt](CREDITS.txt). FRAGO is a fan project. It is not made, approved or supported by Eagle Dynamics.
