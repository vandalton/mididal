# MidiDAL

[![en](https://img.shields.io/badge/lang-en-red.svg)](./README.md)
[![pl](https://img.shields.io/badge/lang-pl-green.svg)](./README.pl.md)

MidiDAL is a DIY PCB design inspired by the MIDIpal from Mutable Instruments.
The MIDIpal is a small device that processes MIDI messages.
It can act as an arpeggiator, split a keyboard into zones or filter messages from selected MIDI channels.

To see what else it can do, take a look at the [MIDIpal manual](https://pichenettes.github.io/mutable-instruments-diy-archive/midipal/manual/).
Several similar devices have appeared over the years, including the [MidiGAL](https://midisizer.com/midigal/) and the [Midibro](https://www.audiothingies.com/midibro/).

## Why did I design MidiDAL?

A few years ago, I decided I wanted to build a device like this.
I ordered a PCB for the original MIDIpal, only to find that some of the parts were hard to come by, especially the 1×8 LCD.
Soldering the surface-mount microcontroller can also be tricky for beginners.

The MidiGAL uses a through-hole microcontroller.
I found the schematic on the project website, but I couldn’t find any Eagle, KiCad or Gerber files I could use to make the board.
The Midibro looks like it was meant to be a commercial product from the start.

I ended up building my MIDIpal with a 2×8 LCD.
I managed to squeeze it in using right-angle pin headers.

<a href="docs/midipal-headers.png"><img src="docs/midipal-headers.png" width="49%" alt="Right-angle pin headers on the MIDIpal board next to the 2×8 LCD"></a>
<a href="docs/midipal-lcd.png"><img src="docs/midipal-lcd.png" width="49%" alt="Side view of the 2×8 LCD mounted on the MIDIpal"></a>

Still, I decided to draw the schematic from scratch and design a board that would be easier for beginners to assemble.
All the components are through-hole, and the display is readily available.
The ATmega runs at 5 V, a suitable supply voltage for operation with a 20 MHz crystal.
I borrowed the idea of adding an external EEPROM from the MidiGAL.

## Version 0.1

[Download the Gerber files from the v0.1 release on GitHub](https://github.com/vandalton/mididal/releases/tag/v0.1).

- [Schematic (PDF)](./docs/mididal-v0.1-schematic.pdf)
- [PCB front (LCD, Bottom) (PDF)](./docs/mididal-v0.1-pcb-bottom.pdf)
- [PCB back (ATmega328P, Top) (PDF)](./docs/mididal-v0.1-pcb-top.pdf)

You’ll find version 0.1 of the board here. I’ve tested the original MIDIpal firmware on it, but I haven’t yet soldered in the EEPROM or tested any firmware that uses it.

<a href="docs/mididal-v0.1-front.png"><img src="docs/mididal-v0.1-front.png" width="49%" alt="Front of MidiDAL v0.1 with the LCD, button and rotary encoder"></a>
<a href="docs/mididal-v0.1-back.png"><img src="docs/mididal-v0.1-back.png" width="49%" alt="Back of MidiDAL v0.1 with the ATmega328P and MIDI sockets"></a>

## License

The MidiDAL schematic and PCB layout by Sławomir "Dalton" Krysztowiak
([daltonlabs.pl](https://daltonlabs.pl/))
are licensed under [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/)
(CC BY-SA 4.0). See [LICENSE](LICENSE) for the full text.

Third-party library definitions embedded in the Eagle files retain their own terms.
The [SparkFun-Switches library](https://github.com/sparkfun/SparkFun-Eagle-Libraries)
used for S2 is also licensed under CC BY-SA 4.0.

Robert Wołgajew (who runs a fascinating website called [Synth Restorer](https://synthrestorer.com/en)),
the author of the `RW_Artronic_2x8` display library, kindly
gave permission to share MidiDAL with his library embedded in the Eagle files.

## Authorship

I designed the MidiDAL schematic and PCB without using AI.
OpenAI’s Codex helped me edit this README and translate it from Polish into English.
