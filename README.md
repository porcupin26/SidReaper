# SidReaper

A VST3 instrument for Windows and Linux built around the Commodore 64's sound chip, the SID. It can load a `.sid` tune, recover the instruments its play routine uses, and let you play, change and save them.

The sound comes from reSIDfp, the cycle-exact emulation behind sidplayfp. Played through SidReaper on one chip, the 16 bundled tunes match stock sidplayfp almost bit for bit: at least 99.8% of the samples are identical, and the rest differ by at most 3 steps of 16-bit audio.

> **Beta software:** SidReaper is in beta and it has bugs. Some songs may not play, or may play incorrectly, in the plug-in or after conversion with `sid-to-reaper`.

> **Source code:** this repository holds the release bundles only. The source code will be provided here later.

## Download

Get the latest bundle for your system under [Releases](../../releases):

- `SidReaper-<version>-windows-x64.zip`
- `SidReaper-<version>-linux-x64.zip`

Each contains the plug-in, the `SidReaper Tunes` folder, the `sid-to-reaper` tool, and the licence and credits.

## Install

Copy the folders `SidReaper.vst3` and `SidReaper Tunes` to:

- **Windows:** `C:\Program Files\Common Files\VST3`
- **Linux:** `~/.vst3`

Rescan plug-ins in your host. SidReaper appears as an instrument by Ridge Lab. It needs a 64-bit host. On Linux the editor needs X11 or XWayland.

## Use a SID tune's instruments

1. Open the **SID TUNE** tab and click a tune. **DISK...** opens files from anywhere else, and **ONLINE** fetches them from a tune server. On Windows you can also drop a file on the panel.
2. SidReaper runs two minutes of the tune on an emulated C64, which takes a second or two, and lists the instruments it found. Each line shows the note it was mostly heard at and how often it was played. Use the arrows to switch to another song in the file.
3. Click an instrument to hear it, then press **LOAD** below the list, or double-click it, to load it. A click alone never changes your sound. **PLAY TUNE** plays the original, for comparison. While it plays, the list marks the instruments sounding at that moment with the voices that play them, such as `▶ 1 3`, and the line under the name reads like `NOW   V1 Bass Pulse   V2 Lead Saw   V3 Hat Noise`.

### Add your own tunes

Put `.sid` files into the folder `SidReaper Tunes`, next to `SidReaper.vst3` in your plug-in folder. They appear in the list within a few seconds, ahead of the bundled ones. Subfolders work too. Updating the plug-in leaves this folder alone.

- **Windows:** `C:\Program Files\Common Files\VST3\SidReaper Tunes` (Windows asks for administrator rights to write here)
- **Linux:** `~/.vst3/SidReaper Tunes`

Sixteen well-known tunes come with the plug-in. The `README.md` in their folder says whose they are.

### Tunes from the internet

**ONLINE** connects to a tune server that speaks [ChipPlayer's API](https://github.com/porcupin26/chipplayer/blob/main/docs/server-api.md). The one typed in already is `chipplayer.dsys.org`, which offers the whole [High Voltage SID Collection](https://www.hvsc.c64.org), more than 50,000 C64 tunes. SidReaper lists only SID tunes from it.

- Click folders to open them, and `..` to go back. **MORE...** at the end of a long list fetches the next part.
- Click the search field, type a title or a composer and press Enter.
- Click a tune to fetch it and list its instruments, as with a tune on your disk. It is stored in your project, so the project opens without the server.
- Click the address at the bottom to use another server.

SidReaper contacts the server only when you press ONLINE. Each request names the plug-in, its version and your system (`SidReaper/1.3.0 (Linux)`), nothing else. On Linux it needs libcurl, which nearly every distribution has. On Windows it uses the system's own WinHTTP.

### Good to know

The loaded tune is stored in your project. Tunes that need the C64's KERNAL or BASIC ROM may not run.

A SID file contains a program, not a list of instruments, so they are worked out from what the program writes to the chip. The name of each is a guess at its role. Notes that are cut short, or that slide into each other, can show up as extra entries.

## Play a tune from REAPER

`sid-to-reaper`, next to the plug-in in the download, turns a tune into a REAPER project:

```bash
./sid-to-reaper Commando.sid Commando.RPP
```

It writes the whole song, up to where it repeats or ends. `--song 3` takes another song of the file, and `--seconds 60` stops earlier. Install SidReaper first, then open the project in REAPER.

The project holds one SidReaper in Multi mode, so all three voices share a chip as they did in the C64. Below it are three MIDI tracks, one per voice. Everything that changes within a note is an automation lane: waveforms, arpeggios, slides, pulse width, envelopes and filter. You can move notes, mute voices or change the chip.

Every other setting the arrangement needs, such as the play mode, the voices and their envelopes, is held by a hidden automation lane of one point. So loading an instrument or a preset on the panel does not undo the project: REAPER sets them back as it plays. Stereo, output gain and the chip itself stay free to change.

- The first bar is silent. In it the tune sets up the chip, which decides how the first envelopes run. Keep it in place.
- Notes and automation sit up to a few milliseconds after the grid, at the moment the tune made each change. A SID's envelopes depend on that, so quantizing them changes the sound.
- Samples are left out, as in The Great Giana Sisters and Vortex. Only the first chip of a tune for several SIDs is used.

## Stereo

A SID has one output, so one chip is mono. For stereo, SidReaper does what C64 owners did and fits a second one: press **DUAL SID**, and every note plays on two chips, one on each side.

- **L C R** on each voice puts it on the left, on both sides, or on the right. Choosing a side switches DUAL SID on.
- **DETUNE**, **PULSE** and **CUTOFF** set how far the two chips differ in pitch, pulse width and filter cutoff. With all three at zero and every voice on C, both sides are the same.
- **WIDTH** goes from mono to fully left and right.
- **SPREAD** places notes that sound together in different places. It also works without DUAL SID.

The same settings apply to **PLAY TUNE**, and they stay when you choose an instrument from a tune. To hear a tune exactly as it was, switch DUAL SID off. Tunes written for two or three SIDs always play in stereo.

Most factory sounds are in stereo. Init, the basses and the drums are mono.

## One instrument per voice

The row under the instrument list reads **LOAD** to **ALL**, **V1**, **V2** or **V3**. Click an instrument to hear it, then press LOAD, or double-click the instrument. **ALL** replaces the whole sound; an instrument from a tune then goes on all three voices. **MODE** in the PLAY panel decides how they play: in **Layer**, the default, every note plays all three at the same time; in **Cycle**, each note takes the next voice, so three notes can sound on one chip. Sounds from MY SOUNDS and FACTORY load exactly as they were saved. **V1**, **V2** or **V3** puts the instrument on that voice only and leaves the other two alone. That works for instruments from a tune, from MY SOUNDS and from FACTORY, so you can take a bass from one tune, a lead from another and a drum from a third. Clicking the big number of a voice chooses it as well, and clicking it again goes back to ALL. The chosen voice has a frame in its colour and a **LOADS HERE** label, the line under the name says where LOAD will put the instrument under the mouse, and the voice lights up briefly when an instrument lands in it.

- In **Cycle** mode, the first instrument placed on one voice switches the play mode to **Layer**. Then every note plays all three voices together, as one sound.
- In **Multi** mode, the voices stay apart: MIDI channels 1, 2 and 3 play voices 1, 2 and 3. The keyboard at the bottom plays all three voices together, so you hear them as one sound. Projects from `sid-to-reaper` are in Multi mode.
- With **Play on click** on, clicking an instrument plays it alone, without your current sound and without changing it.
- The chip has one filter and one player, so they come from the newest instrument that uses them.
- Sync and ring modulation take the oscillator of the voice before, so on a voice of its own, an instrument that uses them takes it from whatever is on that voice now.
- The name shows each voice's instrument, such as `Bass Pulse + Lead Saw + Hat`. Press **SAVE AS NEW** to keep the combination.

## Save a sound

Press **SAVE AS NEW**, type a name and press Enter. The sound appears under **MY SOUNDS**. It is an ordinary `.vstpreset` file, so your host's preset browser can open it too:

- **Windows:** `Documents\VST3 Presets\Ridge Lab\SidReaper`
- **Linux:** `~/.vst3/presets/Ridge Lab/SidReaper`

## The panel

Drag a knob up or down. Hold Shift for fine steps, use the wheel, or right-click for the default. The line under the name shows the full name and value of whatever is under the mouse.

- **Voice 1–3** hold the chip's own controls: waveforms (any combination), sync, ring modulation, test, gate, pulse width, ADSR and filter routing. Coarse and fine pitch, pulse width modulation and vibrato are added by the driver. **GATE** holds the gate open. With **TRACK** off, a voice ignores the keyboard.
- **Sync and ring modulation** take the oscillator of the voice before: 3 drives 1, 1 drives 2, 2 drives 3.
- **Filter** has cutoff, resonance, the three outputs, 3 OFF and EXT, with an envelope, an LFO and key tracking for the cutoff.
- **Chip** selects the model, clock and filter capacitors, and how an individual chip varies.
- **Program** is what gives C64 music its character: a table that changes waveform, pitch, pulse width or cutoff on every player tick. Draw in it with the mouse. Click the ruler to set where it repeats from, or right-click the ruler to hold the last step. In the pitch program, right-click a step to fix its pitch, as in a drum.
- **Play** decides how notes reach the chips:
  - **Layer** (the default): every note plays all three voices at the same time, on a chip of its own. **SIDS** sets how many notes can sound.
  - **Cycle:** notes take turns on the voices, three to a chip, all using voice 1's settings.
  - **Multi:** MIDI channels 1, 2 and 3 play voices 1, 2 and 3. With RESTART on *Raw*, a voice also follows its controls between notes.
  - **PLAYER** is the number of ticks per second. C64 tunes mostly use 50. Higher is smoother.
  - **ADSR RESTART** deals with the SID's habit of starting some notes up to 33 ms late. *Tight* avoids it on free voices. *Hard 1* and *Hard 2* also restart sounding voices cleanly, one or two ticks later. *Raw* leaves the chip alone.

**Play from the computer keyboard:** click anywhere on the panel that is not a text field, then play. **A S D F G H J K L ;** are the white keys from C4, and **W E T Y U O P** the black ones between them. **Z** and **X** move an octave down or up, and **C** and **V** lower or raise the velocity. The keys light up on the keyboard at the bottom. The panel keeps the keys until you click outside it, so REAPER's own shortcuts, such as Space, wait until then. If REAPER keeps the keys to itself, turn on *Send all keyboard input to plug-in* in the FX window's menu.

The top right shows the output, with a second trace for the right side when it differs, and the registers $D400–$D418 as they are on the chip. With DUAL SID on they are those of the left chip, except for voices that sound only on the right. Audio sent to the plug-in's side-chain input reaches the chip's EXT IN pin when **EXT IN** is turned up.

Each sounding 6581 takes about 4% of one modern processor core, so a note with DUAL SID on takes about 8%. Chips at rest take almost nothing.

## Licence and credits

SidReaper is licensed under GPL-2.0-or-later, because it contains libresidfp and libsidplayfp. The licence and the full credits (`LICENSE` and `THIRD-PARTY.md`) are in every bundle.

- [libresidfp](https://github.com/libsidplayfp/libresidfp) 1.3.0 (modified) and [libsidplayfp](https://github.com/libsidplayfp/libsidplayfp) 3.3.0: GPL-2.0-or-later
- [ChipPlayer](https://github.com/porcupin26/chipplayer): the tune server's client, GPL-2.0
- [VST3 SDK](https://github.com/steinbergmedia/vst3sdk) 3.8.1: MIT
- [stb_truetype](https://github.com/nothings/stb): MIT or public domain
- [DejaVu fonts](https://dejavu-fonts.github.io): Bitstream Vera licence

The bundled SID tunes come from the [High Voltage SID Collection](https://www.hvsc.c64.org). The music belongs to its composers and publishers and is not covered by SidReaper's licence.

VST is a registered trademark of Steinberg Media Technologies GmbH.
