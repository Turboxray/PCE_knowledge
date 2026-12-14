# PCE hardware facts (agent reference)

Behavioural facts for the HuC6280 CPU, HuC6270 VDC, HuC6260 VCE, and the
SF2 mapper. Tags: [verified] traced/measured; [observed]; [inferred].

## HuC6280 CPU / banking

- 21-bit physical space; 8 MPR registers; MPRn maps an 8K bank into CPU
  window n×$2000 ($0000/$2000/.../$E000).
- [verified] HuC6280 instruction bytes — TAM = `53 mask`, TMA = `43 mask`.
  pceas 3.24-standalone and 4.10.574.g54f5c73 take the MPR **index**
  in source. Both probes emitted `tam #2` → `53 04`, `tma #2` → `43 04`,
  `tam #$04` → `53 10` (MPR4), `tam #7` → `53 80`. Both rejected
  `#$80` as an index. These listings supersede the previous mask-syntax
  claim. Check the emitted operand when changing assemblers.
- Boot/reset: MPR7 = bank $00. CPU vectors read from ROM offset
  $1FF6-$1FFF: $FFF6 IRQ2(BRK/external), $FFF8 IRQ1(VDC), $FFFA TIQ
  (timer), $FFFC NMI, $FFFE RESET. Sanity check for a valid HuCard dump:
  reset vector hi byte ≥ $C0 (typically $E0xx).
  [verified] One observed reset vector was $E000.
- WRAM: 8K physical bank $F8, conventionally mapped at MPR1 ($2000).
- IRQ handlers in commercial games page in the banks they need and
  restore on exit. Check which of MPR2-6 can change during an IRQ.
  [verified] One timer handler loaded its banks from a RAM table.
  Trace IRQ paths before relying on bank stability.

## VDC (HuC6270)

- Stock VRAM = 64 KiB = $8000 16-bit words. Physical word offsets
  $0000–$7FFF. Mesen `pceVideoRam` byte offset = word offset × 2.
  [verified] A 256-word SATB at $7F00 ↔ capture bytes $FE00–$FFFF.
  [VRAM capacity and units](https://classic.copetti.org/writings/consoles/pc-engine/)
- MAWR/increment state is global: an IRQ handler that writes the VDC
  mid-copy corrupts an in-progress copy. Two safe patterns:
  (a) SEI around the copy; (b) chunked copy, re-establishing MAWR every
  chunk (≤64 words/chunk proven; keeps RCR/TIQ latency low; validated by
  full-game playthrough with zero glitches). [verified]
- [observed] Measured copy loops took 29.6–32.5 CPU cycles/word
  including loop overhead and /RDY. Cost depends on instructions between
  port accesses, video timing and contention. See [port tests](#vram-port-timing).
- BAT entry = word: (palette<<12) | tile_index. NO flip attribute bits
  for BG. Mirrored BG art requires physically mirrored tile copies in
  VRAM. Tile index unit = VRAM word address / 16; index $100 = VRAM
  $1000. [verified] A full BAT at word $0000 reserves one word/cell.
  First pattern after the BAT = $040 for 32×32, $080 for 64×32 or
  32×64. Other VRAM allocations can increase the first usable index.
- SATB sprite entries: 4 words, include h/v flip bits — sprite art never
  needs pre-mirrored copies. Games commonly keep the SATB image in VRAM
  and trigger VDC SATB-DMA.
- RCR raster splits: visible split line = compare value + 1 (off-by-one
  is toward the next line). [verified while tuning window heights]

## VCE (HuC6260)

- Colour word = 9-bit GRB: G = bits 8-6, R = bits 5-3, B = bits 2-0.
  3 bits/channel, 512 colours.
- 32 subpalettes × 16 colours: indices 0-15 BG, 16-31 sprite.

## VRAM port timing

- [verified] CoreGrafx II with Turbo EverDrive Pro. Select VWR and
  repeat `STA $0002` followed by `STA $0003` at high CPU speed. Each
  pair nominally costs 12 CPU cycles. Average across whole fields
  including active display and blanking.

| VCE dot clock | console cycles/pair | Mesen 2.2.1 cycles/pair |
|---|---:|---:|
| 5.37 MHz | 15.51 | 13.47 |
| 7.16 MHz | 12.22 | 12.13 |

- [verified] A separate DMA clear test measured ≈84 words/line at
  5.37 MHz, ≈112 at 7.16 MHz during blanking. Keep CPU port costs,
  VRAM→VRAM DMA throughput and whole-update costs separate.

## SATB and VRAM DMA scheduling

- [verified] Example VDC configuration (hex register indices). SATB source
  R13=$7F00, DCR R0F=$0010 (auto SATB, 256 words per VBlank).
  R10=SOUR, R11=DESR, R12=LENR. Write LENR high last. $01FF requests
  512 words = 32 BG patterns × 16 words. Length is words minus one.
- [observed] Auto SATB occupies the first ≈3 lines at 5.37 MHz.
  Budget the two DMAs serially. A CPU trace of LENR high timestamps
  the request. In a baseline trace, Mesen reported SATB active at
  331 of 338 requests. Frame counters alone cannot locate the first
  DMA bus cycle.
- [verified] Read inputs and set scroll registers while SATB runs.
  Request the VRAM copy. Use the transfer interval for CPU-only work
  such as physics and preparing the next buffer. Defer CPU VRAM reads
  and writes, including BAT writes, because either DMA can stall them.
  Keep pending upload data intact until its last consumer finishes.
  See [paired hardware measurements](test-roms.md#paired-dma-measurements).

## VBlank dot-clock switch

[verified] Example for a high-speed HuC6280, 263 lines, MPR0=$FF.
VCE control at $0400. HSR R0A=$0302, HDR R0B=$051D during display.
HSW + HDS + HDE = 3 + 4 + 6 character periods incl. encoded +1.

1. In VBlank IRQ, write HDR low (HDW) $2B then VCE $05. Line budget
   44 + 13 = 57 characters at 7.16 MHz. CPU speed stays fixed.
2. Enable timer IRQs. With timer stopped ($0C01=0), write $0C00=$0C,
   $0C01=$01, then preload $0C00=$01. At first expiry (13 blocks),
   acknowledge at $1403, write VCE $04
   (5.37 MHz), preload $0C00=$52. The two-block guard is already running.
3. At second expiry, acknowledge and restore HDW $1D (30 × 8 = 240 px).
   Preserve the selected VDC register across the IRQ. Protect MAWR
   setup including short-tile upper-plane seeks. An unconditional
   return to VWR corrupted one 8×8 foreground tile in the Mesen replay.
4. Remaining timer budget = 83 blocks, total 13 + 2 + 83 = 98.
   If work finishes early keep both restoration events armed.
   [observed] Latest HDW restore in the eight Mesen tests was 15,961
   high-speed cycles after IRQ entry. USB telemetry did not sample video.

- [verified] A separate test found unstable frame intervals
  when raising the clock with 43-character line timing.
  Restoring a short HDE immediately after lowering the clock could
  shorten the frame by a line. Delaying HDE one line avoided it.
  HDE and HDW are different fields of HDR. Test them separately.

## SF2 mapper (2.5MB HuCard; Mesen2 + flash carts support it)

- Banks $00-$3F fixed (first 512K of image).
- Banks $40-$7F = one 512K window into 4 pages (image offset
  $080000 + page*$80000), page selected by writing any value to physical
  bank-0 offsets $1FF0-$1FF3 (page 0-3). With MPR7 = bank 0 these sit at
  CPU $FFF0-$FFF3. [verified]
- To read expansion data: latch the page, then map bank ($40 | (b & $3F))
  into an MPR. Writing raw bank numbers ≥ $80 into an MPR reads open
  bus. [verified — real bug hit and fixed]
- pceas: `--sf2` emits the 2.5MB layout.

## Timing

- [verified] NTSC nominal 1,365 master clocks/line. HuC6280 high
  (master/3) = 455 cycles/line, low (master/12) = 113.75 on average.
  263 × 455 = 119,665 high-speed cycles/field. Timer tick = 3,072
  master clocks = 1,024 high-speed cycles. VCE dot clock is independent.
  [Clock divisors](https://pce.nesdev.org/wiki/Timing) ·
  [USB cross-check](test-roms.md#ted-pro-usb-profiling)
- NTSC PCE frame rate ≈ 59.82 Hz. A game observed at ~54 Hz is dropping
  ≈1 frame in 9 — periodic lag pattern, distinguishable from load-based
  slowdown by measuring per-frame (see rom-hacking-methods.md).
  [verified] One trace showed 11% dropped frames and 53.4 effective fps.
