# Developer archaeology (agent reference)

The codec, record layouts and timing figures below describe one
reverse-engineered Konami engine. The tilemap section compares two
engines. Treat recurring patterns as hypotheses and verify each target.

## Konami graphics compression [verified bit-exact]

Single codec for tiles, sprites, and BAT screen maps.

- Stream layout: [header][16-byte dict table][tokens...][terminator $FF].
- Header: bit7 = writer select (1 = sprite writer), bits 6-0 = dictionary
  length (0 = no dict pass). ~10 token types (literals/runs/dict refs).
- Writer = WRAM ring buffer flushed to VRAM: tile writer 128-byte chunks,
  sprite writer 32-byte chunks. Dictionary variant remaps each chunk in
  place before flush via a 9-pass keyed ROL bit-pipeline over 4 byte
  columns (key = the 16-byte table; data bits feed back into the key
  stream).
- Flip synthesis at decompress time (sprite writer only): load event
  carries p1 = bit0 hflip / bit1 vflip. hflip = bit-reverse each byte on
  buffer store (BEFORE dict remap — but bit-reversal COMMUTES with the
  remap pipeline [verified: property-tested + 92/92 shipped variants]);
  vflip = flush chunk in descending pair order (= per 16-word chunk,
  words 0-7 reversed and 8-15 reversed). Effect: every cell mirrored IN
  PLACE, cell order unchanged, uniform across the block. No per-tile
  flip control exists in the stream format.
- Why flips exist: PCE BAT has no flip bits, so mirrored BG art must
  physically exist in VRAM; the tilemap places mirrored tile indices in
  reversed order to complete an image mirror. One stored orientation +
  up to 3 synthesized mirrors, each decompressed to its own VRAM region
  (observed: same stream to 4 adjacent VRAM areas, plain/h/v/both).
- Header writer bit ≠ content format: tile-format data ships behind the
  sprite writer and vice versa. Classify content independently.
- Observed scale: ~62% of the 1MB ROM = compressed graphics, ≈2:1 ratio.

## Sequence-table asset loading [verified]

- One engine used a 107-slot table at a fixed bank address.
  table[slot] → pointer → list of entry points (word list, $FFFF
  terminator) → record chains:
  - [bank][p1][dst.w][src.w] : 6-byte compressed-stream load
  - [$FE][a.w][b.w][c.w]     : 7-byte VRAM→VRAM copy (VCOPY)
  - [$FF]                    : end
- One game area (level segment, cutscene, menu, character select) owns
  ≥1 slots; a level owns several (initial, mid-level, boss). Character
  art = per-character slots, loaded lazily at select.
- CRITICAL: slot indices and the runtime "level id" RAM byte are
  DIFFERENT id spaces with overlapping small values. Tag assets with
  both, separately.
- A level byte can encode both the first stage and pre-game menus.
  Log it during menus, attract mode, gameplay and transitions. Find
  an independent in-game flag to disambiguate shared values. Special
  stages can have nonconsecutive IDs.

## Animation engines [verified]

- Scheduled re-decompression can dominate frame cost. In one trace,
  animated scenery caused one dropped frame per nine. In a cutscene,
  repeated streams accounted for approximately 98% of decompression
  traffic. Some animations used VRAM-to-VRAM copies instead.
- Diagnostic: rhythmic/periodic slowdown → suspect scheduled
  re-decompression before sprite overdraw.
- Hack consequence: replacing the decompressor with straight copies of
  pre-extracted data eliminates the cost (SF2 expansion pattern).

## Screens as data [verified]

Title/ending/interstitial screens = compressed BAT maps through the same
codec, decoded to VRAM $0000. Recognition signature: dst $0000 + size an
exact multiple of a 32×32 screen (1024 words; also seen 64×32, 4-screen)
+ decoded words parse as (pal<<12|tile) with tile indices ≥ ~$110 and few
distinct palette nibbles. Distinguish from SATB data: SATB = 4-word
records, different structure.

## Palettes / fades [verified]

- ROM palette block: [count-1] then per 8-colour group [mask][8 low
  bytes]; colour9 = low | (((mask>>(7-k))&1)<<8) for colour k.
- Fades are PRE-BAKED: each fade step is its own palette block chain in
  ROM. Recolour hacks must propagate edits through fade chains or fades
  snap to stock colours.
- Duplicate palette entries sometimes mask stored pixel detail; a
  recolour can reveal art that was always in the tiles.

## Tilemaps (formats differ per title — never assume)

- [verified] A column-based map used 32×32-pixel metatiles in
  column-major order with no screen boundaries.
- [verified] Screen-based map. Combine each 8-bit metatile index with
  its ninth bit from a separate 1-bit plane. Check the plane when
  low indices alone select plausible but incorrect tiles.

## General habits (priors for new Konami targets)

- Central routines take zero-page pointers to parameter blocks (easy
  hook/trace points).
- IRQ handlers page their own banks and restore; minimal fixed-bank
  assumptions.
- Per-context lazy loading everywhere (characters, level sections).
