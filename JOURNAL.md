---
title: "65C816 Homebrew Computer"
github: "https://github.com/Link-Games/BJZ-16"
description: "I am making a homebrew 16 bit computer based on the WDC 65C816 CPU from the 80s. I am building it because I love 80s computers, and I want to dive into hardware design and assembly coding!"
created_at: "2026-12-01"
total_time: "7h 18m"
---

# December 1, 2026: Set up repository and KiCad
<!-- fabricate:entry 4338 -->

I set up Github repository and KiCad project and added 65xx cpu library to the project with correct credit for the lisence. I also started work on the schematic. I added the CPU and connected most pins to labels and set up data and address bus.

![](https://fabricate.hackclub-assets.com/063bd317efb3b0695e2a2ec5cfa410d46ffe620600d37f4097fed388659f444a/image-png/image.png)
![](https://fabricate.hackclub-assets.com/5e20f75ad6f790460c5687b6f3c8755d8adc2e8e86218533c439de2c132d5e02/image-png/image.png)
![](https://fabricate.hackclub-assets.com/e8e3531bc9213669bd15f50198e6d7d98f8cc5910103e7d7f4bc0ac82b6d2ebb/image-png/image.png)

**Total time spent: 1h**

# December 1, 2026 (entry 2): Made clock generator
<!-- fabricate:entry 4340 -->

I created a clock generator that generates 2 opposite clock signals at half speed from a oscillator. I also get started on the data and address bus demultiplexer.

![](https://fabricate.hackclub-assets.com/10898f792eb460ac07e314d199b50038f9dac336042b44616b048d2a66201a2a/image-png/image.png)

**Total time spent: 18m**

# December 2, 2026: Finished bus demultiplexer
<!-- fabricate:entry 4465 -->

I finished the bus demultiplexer that separates the data bus from the address bus on different parts of the clock cycle. I also used the extra flip flip to implement a clock divider to have 2 selectable frequencies.
![](https://fabricate.hackclub-assets.com/af324b63717b953f8291be220b39d6eff21d1e68539e7d9b5e36acce6271385a/image-png/image.png)

**Total time spent: 30m**

# December 3, 2026: Chose design outline
<!-- fabricate:entry 4607 -->

I made an outline of what hardware my computer would use and planned what chips were going to be used for what functions and how much static RAM and ROM i wanted.

![](https://fabricate.hackclub-assets.com/22995a6711cdd89db4269a14c39dfb175bc2a8bac50d3af844772cd06bf09c6a/image-png/image.png)

**Total time spent: 12m**

# December 5, 2026: Early memory map design
<!-- fabricate:entry 4800 -->

I created a memory map that has all necessary items for a functioning computer. it has 44KB of ram on bank 0 for stack and direct page, 4KB of IO space for peripherals (PS/2, Serial, CF Card, interrupt controller, user port with space for more) and 16KB of ROM for vectors and simple boot ROM. 512KB of RAM is available from banks $01-$08 (High RAM). 512KB of ROM is available from banks $F8-$FF. I have not decided yet what I want to do with the banks in between, but they will probably be for expansion RAM and memory mapped expansion bus.
![](https://fabricate.hackclub-assets.com/a733e5d3f04d67ebb02b1b0542fa91fa5d69fb565eaa1bc3055d13e662aea15d/image-png/image.png)

**Total time spent: 48m**

# December 5, 2026 (entry 2): Started GAL decoding logic
<!-- fabricate:entry 4809 -->

I am planning on using GAL chips to control chip select lines, so i need to learn CUPL. I found 2 very useful Tutorials:
https://pages.uoregon.edu/torrence/432/docs/CUPL.html
https://ece-classes.usc.edu/ee459/library/documents/CUPL_Reference.pdf
I started writing the HDL. I created the header and figured out what pins were needed to decode High RAM area.
![](https://fabricate.hackclub-assets.com/d76168b99f778a1962216dccca73cc047454dc502c4ce01c13221d40e24f749f/image-png/image.png)

**Total time spent: 12m**

# December 5, 2026 (entry 3): RAM CS glue logic
<!-- fabricate:entry 4835 -->

I implemented the GLUE logic for chip select for the RAM on banks $01-$08 (not first 44KB of bank $00 yet) and I tested it in [Digital](https://github.com/hneemann/Digital), and it works perfectly!
![](https://fabricate.hackclub-assets.com/feff4c58a9436305f0e6312fdf9a3fe6e3438d4f0c777442343abee117a1c1e7/image-png/image.png)

**Total time spent: 1h**

# December 5, 2026 (entry 4): Added GAL to KiCad
<!-- fabricate:entry 4839 -->

I created a KiCad Schematic symbol for my specific address decoder and put it in the schematic and wired it up. I also fixed something in the HDL and reorganized the schematic into sections
![](https://fabricate.hackclub-assets.com/d8e9c3060c6faeb975cf66d5dc4916352ee5ae03a1819184207aad3dbe33e561/image-png/image.png)
![](https://fabricate.hackclub-assets.com/97e3944f5a872f2ae501c020d94530a87ea54b65f8419fa6bb44bcd11e672c5f/image-png/image.png)

**Total time spent: 18m**

# December 6, 2026: Added Bank $00 RAM decoding
<!-- fabricate:entry 4990 -->

I finished doing the bank $00 RAM decoding for the first 44KB of RAM, which took quite a bit more parameters, so I had to move the RAM chip enable to a different pin on the GAL that allowed for more product terms. I also cleaned the code to make it easier to decode other chip enables. 
![](https://fabricate.hackclub-assets.com/850cfcd8bc9b5cb9d5d516970fba4e1b88a30b27513901ba9231a3c8abc540e0/image-png/image.png)

**Total time spent: 42m**

# December 6, 2026 (entry 2): Did ROM and IO CS decoding and chose ROM and RAM chips
<!-- fabricate:entry 4994 -->

I fully completed ROM and IO chip selection and started work on putting in the ram and rom chips. I also had to choose ROM and RAM chips that worked at my desired speed. I had to bump down CPU speed to 12mHz to be able to easily squeeze the RAM timing with 0 waitstates (still using normal ram chips). ROM and IO will need waitstates, so I will have to do that later.

![](https://fabricate.hackclub-assets.com/54d109271d41d3e4633bb8798ce3588ab1d24d1fa44986aabb59c402c164e1e8/image-png/image.png)
![](https://fabricate.hackclub-assets.com/d5e65253fcf7a380eb6c212ce95de01e114f9140975fe00676d673320b107c99/image-png/image.png)

**Total time spent: 48m**

# December 6, 2026 (entry 3): Created Waitstate generator
<!-- fabricate:entry 5002 -->

I need waitstates for the ROM and IO because they can not deliver the data fast enough for 1 clock cycle at 12mHz. I have designed a waitstate generator that pauses the CPU for either 1 or 2 or 3 clock cycles. It is a pretty simple design and it was cobbled together, so hopefully it works.

![](https://fabricate.hackclub-assets.com/abcbb2a45eb29cc9d88c73853d58842be17c799ed726d1f2ca90cb454227eb47/image-png/image.png)

**Total time spent: 42m**

# December 7, 2026: Improved waitstate generator
<!-- fabricate:entry 5142 -->

With a bit of help from 256ByteRam on the usagi electric discord server, we optimized my waitstate generator design so it only uses 2 chips, is faster because less gates are in the logic path and there is no longer any wire-ORing. (top is mine, bottom is new design)
![](https://fabricate.hackclub-assets.com/52f6bc2cf5339527d6a3e50396222887d9ba425f5b67fa0d647193d1f060fe6e/image-png/Waitstate%20Generator.png)

**Total time spent: 30m**

# December 7, 2026 (entry 2): Put waitstate generator into KiCad
<!-- fabricate:entry 5150 -->

After adding an open collector output on the ready signal of the waitstate generator so other peripherals can pull it low (CPU, expansion cards etc), I put it into kicad.
![](https://fabricate.hackclub-assets.com/072bab5b7ef153636a5be98d9ee9c96871c86f723552ed107817e5ecd36b0543/image-png/image.png)

**Total time spent: 18m**
