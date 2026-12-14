# Test ROMs / measurement harnesses (agent reference)

Targets — pceas, Mesen 2.2.1, Turbo EverDrive Pro (TED Pro) USB.

## pceas facts [verified]

- HuC assembler flags include `--raw` plain HuCard
  image, `--sf2` 2.5MB SF2 layout, `-o <file>` output name, `-S` symbol
  file, `-l N` listing level.
- NO command-line define/equate option (tested v4.10.x: "unknown
  option"). Variant builds: write an equates include from the build
  script, `include` it in source.
- Patch-ROM idiom: `incbin` the original ROM, then `.org` + emit bytes
  over patched locations. The assembly source defines the patch list.
- TAM/TMA source index vs encoded mask. Check
  [tested versions and emitted bytes](pce-hardware.md#huc6280-cpu--banking).

## Emulator-side harnesses (Mesen2 Lua)

- Frame-lag counter [verified]: count emulated frames vs the game's own
  per-frame heartbeat byte; report dropped % + effective fps.
- Cost profiler [verified] — exec hooks, Δ`emu.getMasterClock()`/3 at
  constant high CPU speed, 455 cycles/line. The prior 113.75 value
  applies at low speed. [Clock units](pce-hardware.md#timing)
- [verified] Mixed VCE dot clocks affected `emu.getScreenBuffer()`
  geometry even with the faster clock confined to VBlank. The
  captures were 292×242 or 1168×968 with the same overscan settings.
  Check shape per field. For 4× expansion of a 5.37 MHz picture,
  sample both axes at stride 4 before comparing 240×224 pixels.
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

## TED Pro USB profiling

[verified] Use a powered console with the TED Pro outside service
mode, MPR0=$FF, fixed field period and enough idle time to send the
longest packet.

1. Identify STM32 USB serial VID:PID `0483:5740` and confirm device
   ID $20. Reset to the menu, copy the image to `usb-games/`, request
   a load, check status and issue start. Set the host receive timeout
   longer than the replay.
2. For ROM → host, write bytes to CPU $1FF0, I/O bank $FF. Header
   `2B D4 22 DD lenLo lenHi`, then exactly that many payload bytes.
   $22 = USB write, $DD = complement. Distinguish the SF2 mapper
   latch at bank $00 offset $1FF0 (CPU $FFF0 with MPR7=$00).
3. Replay identical pad bytes. After work, send a fixed-length packet
   and prepare the next input. Count idle passes until VBlank IRQ.
   Initialise X=Y=0 and a flag in absolute WRAM to 1. The IRQ clears
   the flag and preserves X/Y. Each continuing pass takes 15 cycles
   with either path through the six-cycle counter increment. Keep the
   flag outside the direct page so LDA uses absolute addressing.

   ```asm
   idle:
       inx
       bne counted
       iny
   counted:
       lda vblank_flag
       bne idle
   ```

4. Decode the idle count as `X + 256 × Y`. Packet n contains idle
   passes for update n−1 and poll passes for update n. For N updates
   collect N+1 packets. Discard the first idle sample and the last
   state sample. Check sequence numbers, lengths, checksums, input
   position, simulation state, sprite counts and DMA phase. Reject
   overruns or diverging replays before comparing measurements.
5. Compute `elapsed[n] = field_cycles − 15 × idle[n+1] − overhead[stage[n]]`.
   In Mesen, use the identical instrumented binary. For each pending
   timer IRQ stage take the median of
   `field_cycles − 15 × idle[n+1] − cycles(IRQ entry to work done)`.
   Recalibrate after changes to code, packet length or interrupt timing.
6. Compute `active = elapsed − poll`. For a skipped poll, subtract zero.
   Otherwise subtract only the fixed setup cost and the number of passes
   times the loop cost. VDC stalls and IRQ service inside the loop count
   as work. Cross-check against $0C00 before timer stop, accounting
   for reloads. Exclude expired or ambiguous timer samples from this
   cross-check. Quantization and logging overhead limit peak comparisons.

### Paired DMA measurements

[verified] Compare three schedules using identical input. Two passes
per schedule produced byte-identical captures within each pair. Each
pass covered 2,800 updates, including 2,519 with scrolling and 338 with
a 512-word VRAM copy. Track transfers by DMA phase changes. A simulation
tick can pause independently of the display.

These calibration values apply only to this test. Each field carried a
46-byte report. Costs use high-speed CPU cycles.

- Fixed clock, either schedule. Overhead 2,813. Poll cost when used
  was `24 + 26 × passes`.
- Switched clock. Overhead 2,823 / 2,958 / 3,018 for timer stages
  0 / 1 / 2 respectively. Poll cost when used was `24 + 33 × passes`.

Load is active cycles divided by 119,665 cycles per field. Scrolling
load covers updates where the camera position changed. The copy column
averages **whole updates** containing a copy. The final column gives
mean active cycles on hardware minus Mesen for the same binary.

| Schedule | Mean load | Scrolling | Peak | Cycles on copy updates | Console − Mesen |
|---|---:|---:|---:|---:|---:|
| Baseline | 42.62% | 46.42% | 84.50% | 52,790 | +620 |
| CPU work during DMA | 42.22% | 45.97% | 84.50% | 51,431 | +626 |
| CPU work during DMA and faster VBlank | 42.12% | 45.88% | 84.48% | 50,739 | +555 |

- [observed] [Overlapping CPU work with DMA](pce-hardware.md#satb-and-vram-dma-scheduling)
  saved about 1,358 cycles per copy update before rounding. The
  [clock switch](pce-hardware.md#vblank-dot-clock-switch) saved another
  692. The cutoff stayed at 98 timer blocks. Peaks differed by only
  25 cycles. Measure the busiest updates separately from transfer
  averages. These numbers do not isolate DMA duration or establish
  a universal correction for emulator timing.

## TBD

- Minimal HuCard skeleton (vectors, init, VDC regs) for standalone test
  ROMs.
- RCR and display-phase-specific /RDY tests. Whole-frame averages in
  [VRAM port timing](pce-hardware.md#vram-port-timing).
- SGX dual-VDC (VPC) experiments.
