# Test ROMs / measurement harnesses (agent reference)

Thin file; grows as harnesses are proven. TBD = not yet written up.

## pceas facts [verified]

- HuC assembler flags include `--raw` plain HuCard
  image, `--sf2` 2.5MB SF2 layout, `-o <file>` output name, `-S` symbol
  file, `-l N` listing level.
- NO command-line define/equate option (tested v4.10.x: "unknown
  option"). Variant builds: write an equates include from the build
  script, `include` it in source.
- Patch-ROM idiom: `incbin` the original ROM, then `.org` + emit bytes
  over patched locations. The assembly source defines the patch list.

## Emulator-side harnesses (Mesen2 Lua) — often better than a test ROM

- Frame-lag counter [verified]: count emulated frames vs the game's own
  per-frame heartbeat byte; report dropped % + effective fps.
- Cost profiler [verified]: exec callbacks on suspect routines, cycle
  sampling, express per-frame cost in scanlines (1 NTSC scanline ≈
  113.75 CPU cycles @7.16MHz).
- State watch [verified]: log per-frame changes across a RAM range to
  identify mode/level/progress bytes.
- Fallthrough canary + ROM watchpoints [verified]: monitors that must
  stay silent across a full playthrough; regression proof for hooks.
- Mesen2 Lua API notes: `emu.addMemoryCallback(fn, emu.callbackType.
  exec|read|write, from, to, emu.cpuType.pce, emu.memType.pceMemory|
  pcePrgRom)`; `emu.read/read16(addr, memType, signed)`;
  `emu.addEventCallback(fn, emu.eventType.endFrame)`;
  `emu.breakExecution()`; draw HUD via `emu.drawString`. pcePrgRom
  callbacks use absolute ROM offsets; pceMemory uses CPU addresses.

## TBD

- Minimal HuCard skeleton (vectors, init, VDC regs) for standalone test
  ROMs.
- RCR / /RDY timing measurement ROMs.
- SGX dual-VDC (VPC) experiments.
