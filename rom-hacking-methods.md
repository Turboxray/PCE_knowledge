# ROM hacking methods (agent reference)

[verified] Procedures tested end to end in Mesen 2 using the Lua API,
PCE debugger and SF2 mapper support.

## Load-hook pattern [verified]

Precondition: game funnels asset loads through a central routine driven
by small event records (typical: zero-page pointer to
[bank][params][dst][src]-style records).

Procedure:
1. Trace the funnel: `emu.addMemoryCallback(fn, emu.callbackType.exec,
   addr, addr, emu.cpuType.pce, emu.memType.pceMemory)`; inside, read
   the record via the game's own ZP pointer; log all fields + frame +
   state bytes.
2. Define asset identity = full tuple of matchable fields, INCLUDING
   transform params (e.g. [bank][src][flip]). Games request the same
   stream with different flip params; each variant needs its own
   replacement asset.
3. Patch minimal JMP at the call site → springboard → handler. Handler:
   match tuple against table; hit → serve replacement (map expansion
   bank, copy); miss → jump to original code (MUST degrade to stock
   behaviour, never garbage).
4. Table layout that works: bucket by bank byte; fixed-size records;
   linear scan is negligible vs the replaced decompression.
5. Copy loop: chunked (≤64 words) with MAWR re-established per chunk =
   no SEI needed IF verified that no IRQ path writes MAWR and the mapper
   latch state is IRQ-safe. Verify both by trace before removing SEI.

## Free space / springboards [verified]

- Real handler lives in any bank; fixed-bank footprint = springboard
  only (save reg, map handler bank into spare MPR, JSR, restore).
- Maintain an explicit ledger of claimed free bytes. Failure mode:
  two patches assembled over the same free run; only detected by
  building ALL variants and diffing. Always build the full matrix.

## Verification methodology

- Reimplement the target format (Python) and require BIT-EXACT match
  against live VRAM captures before trusting any derived tooling.
  "Close" = not understood. [verified: 54/54 streams, then 603 variants]
- Coverage = runtime ∪ static: full-playthrough traces (what was played)
  ∪ walk of the game's own load tables (what wasn't). Diff the sets;
  investigate leftovers individually.
- Canaries on the patched build: (a) exec monitor on the original code
  path — must never fire once coverage is complete; (b) watchpoints on
  ROM regions believed dead (zero them at build time too). Acceptance:
  zero hits across a full playthrough incl. secret/special content.
  [verified: this caught two real hook bugs]
- State-byte discovery: per-frame change log over a candidate RAM range
  while the human plays through phases. Caution: multiple id spaces can
  share small values (e.g. "current level" RAM byte vs load-table slot
  index are DIFFERENT numberings — tag data with both, never merge).
  [verified: merging them mislabelled assets]

## Clean-room distribution [verified]

- Never ship ROM-derived data. Ship: manifest (per-asset offsets, sizes,
  params — product of your RE) + scripts that extract/build from the
  USER'S dump. Validate the dump: exact expected size passes; size+512
  = headered, strip in place; else abort. Optionally sanity-check the
  reset vector.
- Patch formats: IPS/xdelta against the headerless original.
- pceas has NO command-line define option ("unknown option" as of
  v4.10.x). Variant builds: build script writes a small equates include
  before each invocation.
- If replacing compressed assets wholesale (SF2 expansion), zero the
  dead original region at build time; pairs with watchpoint canary as
  proof nothing reads it.

## Measurement [verified]

- Frame-lag counter (Lua): emulated frame count vs the game's per-frame
  heartbeat byte; report dropped-frame % and effective fps. Baseline
  before patching. One measured patch reduced dropped frames
  from 11% to zero and increased effective frame rate from 53.4 to 60.0.
- Cost attribution [verified] — sample `emu.getMasterClock()` at exec
  callbacks. NTSC scanlines ≈ Δmaster/1365. At constant CPU speed,
  ΔCPU = Δmaster/3 (high) or Δmaster/12 (low). The earlier
  113.75 cycles/line figure belongs to low speed. High speed gives
  455 cycles/line. See [clock units](pce-hardware.md#timing).

## Windows tooling gotchas (host side)

- PowerShell mangles `$(...)` and `$var` inside inline python -c; write
  script files instead.
- cmd batch files need CRLF line endings for `call :label` to work.
- .NET file APIs ([IO.File]::...) resolve relative paths against the
  process CWD, not the PowerShell location; always pass absolute paths.
