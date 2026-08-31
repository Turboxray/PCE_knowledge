# PCE hardware facts (agent reference)

Behavioural facts for the HuC6280 CPU, HuC6270 VDC, HuC6260 VCE, and the
SF2 mapper. Tags: [verified] traced/measured; [observed]; [inferred].

## HuC6280 CPU / banking

- 21-bit physical space; 8 MPR registers; MPRn maps an 8K bank into CPU
  window n×$2000 ($0000/$2000/.../$E000).
- TAM/TMA operands are BITMASKS, not indices: `tam #$04` = MPR2,
  `tam #$80` = MPR7. pceas accepts the mask form. [verified]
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

- VRAM word-addressed, 64K words stock. Writes via MAWR + auto-increment.
- MAWR/increment state is global: an IRQ handler that writes the VDC
  mid-copy corrupts an in-progress copy. Two safe patterns:
  (a) SEI around the copy; (b) chunked copy, re-establishing MAWR every
  chunk (≤64 words/chunk proven; keeps RCR/TIQ latency low; validated by
  full-game playthrough with zero glitches). [verified]
- VRAM write cost: measured in-game copy loops run ~29.6-32.5 CPU
  cycles/word due to /RDY stalls. Planning number: ~30 cyc/word, NOT the
  instruction-count sum. [verified, measured]
- BAT entry = word: (palette<<12) | tile_index. NO flip attribute bits
  for BG. Mirrored BG art requires physically mirrored tile copies in
  VRAM. Tile index unit = VRAM word address / 16; index $100 = VRAM
  $1000. BAT itself typically at VRAM $0000, so valid tile indices in
  screen maps start ≥ ~$110 when BAT is 32×32/64×32. [verified]
- SATB sprite entries: 4 words, include h/v flip bits — sprite art never
  needs pre-mirrored copies. Games commonly keep the SATB image in VRAM
  and trigger VDC SATB-DMA.
- RCR raster splits: visible split line = compare value + 1 (off-by-one
  is toward the next line). [verified while tuning window heights]

## VCE (HuC6260)

- Colour word = 9-bit GRB: G = bits 8-6, R = bits 5-3, B = bits 2-0.
  3 bits/channel, 512 colours.
- 32 subpalettes × 16 colours: indices 0-15 BG, 16-31 sprite.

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

- NTSC PCE frame rate ≈ 59.82 Hz. A game observed at ~54 Hz is dropping
  ≈1 frame in 9 — periodic lag pattern, distinguishable from load-based
  slowdown by measuring per-frame (see rom-hacking-methods.md).
  [verified] One trace showed 11% dropped frames and 53.4 effective fps.
