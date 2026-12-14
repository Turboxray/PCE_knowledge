# Instructions for agents working on this repo

AUDIENCE: these documents are context for AI assistants/agents, not
tutorials for humans. Humans ask their agent to explain; the files feed
the agent. When adding or editing content:

- Dense declarative facts. Exact addresses, register names, byte
  layouts, measured numbers. No narrative, no motivational prose, no
  storytelling.
- Tag claims: [verified] = traced/measured/reproduced bit-exactly;
  [observed] = seen in captures, mechanism unproven; [inferred] =
  consistent with evidence, unproven. Never present an inference as
  fact.
- Flag disambiguation traps explicitly (e.g. overlapping id spaces,
  header-vs-content format).
- Procedures as numbered steps with preconditions and failure modes.
- Only knowledge actually proven in real projects goes in; TBD sections
  mark known unknowns.
- Public repo: commit messages carry NO AI attribution trailers
  (owner's policy). Credit/attribution decisions belong to Turboxray.
- Use GitHub noreply addresses for public commit metadata. Check both
  author and committer identities when working in a new clone.
- Keep reusable findings only. Omit game titles, project names, links
  to source repositories, local paths, build IDs and personal details.
  Give hardware, tool versions, test conditions, procedure, results
  and limits. Label engine-specific observations and workload-specific
  timings. Describe variants by the technique under test.
- Multiple sessions write here: `git pull` BEFORE editing, push right
  after committing. If new evidence contradicts a [verified] claim,
  correct the file and note what overturned it.
