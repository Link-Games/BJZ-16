# BJZ-16
A WDC 65C816 based homebrew computer<br>
## Design
### Hardware:
65C816 @ 12MHz<br>
512KB SRAM expandable to 8MB with expansion card (IS61C5128AL-10TLI for now)<br>
512KB ROM<br>
16C550 Dual UART with FIFO buffer<br>
8259 Programmable Interrupt Controller<br>
CF Card interface<br>
65C22 User port<br>
Expansion ports each allocated 512KB of address space<br>
Logic implemented with GAL22V10 chips<br>

### Memory Map

| Offset | Bank `$00` | Bank `$01`–`$08` | Bank `$`–`$` | Bank `$`–`$` | Bank `$F8`–`$FF` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`$0000`–`$AFFF`** | Low RAM (shadowed) (44KB) | High RAM (512KB) | expansion ram | expansion bus | ROM (512KB) |
| **`$B000`–`$BFFF`** | Integrated IO (4KB) | (cont.) |  |  | (cont.) |
| **`$C000`–`$FFFF`** | Boot ROM (shadowed) (16KB) | (cont.) |  |  | (cont.) |

## Credits
[65xx KiCad Footprints](http://github.com/Alarm-Siren/6502-kicad-library)<br>
Thanks to 256ByteRam over on the [Usagi Electric Discord](discord.gg/p7UsfHD) for helping with optimizing the waitstate generator

## AI Disclosure
I used AI in this project to learn CUPL, as I have zero experience. AI did not write the code for me. I used it as a learning resource, as I found it hard to find details on this language, because it is outdated.
