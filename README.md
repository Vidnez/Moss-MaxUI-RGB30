# MOSS firmware for MaxUI (RGB30)

This is an unofficial fork of MOSS firmware, adapted to serve as the operating system base for the MaxUI frontend on the Powkiddy RGB30. MOSS is itself a pared-down fork of [JELOS](https://github.com/JustEnoughLinuxOS/distribution).

You can [get the latest MOSS firmware build for MaxUI here.](https://github.com/Vidnez/Moss-MaxUI-RGB30/releases)

## Why the name change?

Two reasons. The first is practical. Installing a JELOS update over MOSS, or vice versa, would break _everything_. JELOS has a built-in feature that prevents accidentally updating from a different distro. The name change takes advantage of this existing feature. The second is expectations. While MOSS is just JELOS under the hood, it doesn't support all the things people love about JELOS so it would be misleading to call it JELOS. My plan is to treat it like the frozen firmware of the nand-based devices MinUI supports.
