# PCE_knowledge

Reference corpus for AI assistants/agents working on NEC PC Engine /
TurboGrafx-16 reverse engineering, ROM hacking, and homebrew. Load the
relevant files into the agent's context; the agent answers human
questions from them.

Content is written for machine consumption: dense declarative facts,
exact addresses and formats, verification status marked. Not tutorial
prose — ask your agent to explain anything in depth.

Provenance: hands-on reverse engineering and measurement by **Turboxray**
(with agentic assistance). Verification tags used throughout:
`[verified]` = traced/measured/reproduced bit-exactly; `[observed]` =
seen in captures, mechanism not fully proven; `[inferred]` = consistent
with evidence, unproven.

## Files

| file | scope |
|---|---|
| [pce-hardware.md](pce-hardware.md) | HuC6280/VDC/VCE/SF2 mapper, VRAM waits, SATB/DMA scheduling, VBlank dot-clock switching |
| [rom-hacking-methods.md](rom-hacking-methods.md) | Procedures: hooks, tracing, verification, clean-room asset pipelines |
| [developer-archaeology.md](developer-archaeology.md) | Konami engine patterns in compression, asset loading, animation, palettes and tilemaps |
| [test-roms.md](test-roms.md) | pceas operand encoding, Mesen tracing, TED Pro USB profiling and timing validation |
| [cd-hacking.md](cd-hacking.md) | CD-ROM² (placeholder) |

## Scope

Keep the method, test conditions, measurements and limits of each
finding. Omit source projects, game titles, build IDs and local paths.
Distinguish hardware behaviour from patterns seen in a single engine.
