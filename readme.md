# Game Frame V2 firmware, maintained fork

Firmware for Game Frame, the 16×16 LED pixel display by
[LEDSEQ](https://ledseq.com). Jeremy Williams wrote it and published it at
[Jerware/GameFrameV2](https://github.com/Jerware/GameFrameV2), which has had no
commits since September 2020. This fork keeps it building with current tools.

## Status

The firmware builds with `arduino-cli` and Teensy core 1.62.0 for Teensy LC and
Teensy 3.2, the two boards the original source supports. CI builds both on
every change and keeps the `.hex` files as artifacts.

It has not been tested on a frame yet. Until it has, `firmware/gameFrameV2.hex`
stays the original LEDSEQ build, and the CI builds are for testing only.

## Changes from upstream

- **SdFat 2**, which comes with the Teensy core, replaces the SdFat beta from
  2015. It reads exFAT as well as FAT16 and FAT32, so cards over 32 GB no
  longer need to be reformatted. SdFat 2 has no `vwd()`; a handle on the root
  directory takes its place, since every caller had just changed to the root.
- **Folder name buffer.** `nextImage()` kept the folder name in 9 bytes while
  `getName()` writes up to 13. SdFat 2 returns long names, so a long folder
  name would have overwritten the stack. The buffer now has 13 bytes, as in
  `initGameFrame()`.
- **System folders.** The check meant to skip `00system` skipped every folder
  with `0` as its first or second character. It now skips names that start
  with `00`.
- **IRremote 3.5**, which comes with the Teensy core, replaces IRremote 2. The
  `decode(&results)` calls still compile, with deprecation warnings.
  IRremote 3 reports NEC codes in a different bit order, so remote codes
  stored by the original firmware may not match and may have to be learned
  again.
- **Teensy LC** only fits with link-time optimisation (`opt=oslto`): 63,196 of
  63,488 bytes.

## Build

```sh
arduino-cli config add board_manager.additional_urls https://www.pjrc.com/teensy/package_teensy_index.json
arduino-cli core update-index
arduino-cli core install teensy:avr@1.62.0

mkdir -p build/gameFrameV2 && cp gameFrameV2.ino build/gameFrameV2/
arduino-cli compile --fqbn teensy:avr:teensyLC --board-options opt=oslto \
  --libraries libraries --output-dir out build/gameFrameV2
```

Use `--fqbn teensy:avr:teensy31` for a Teensy 3.2. Flash
`out/gameFrameV2.ino.hex` with the Teensy Loader. LEDSEQ's note in the source
still applies: altering the firmware voids the warranty.

## SD card

The stock card is in `sd/sd_master_v2.zip`. For more art and a tool that keeps
a card in step with a repository, see
[sapn95/gameframe-art](https://github.com/sapn95/gameframe-art).

## Licence

GPL-3.0, as upstream (see `LICENSE`).
