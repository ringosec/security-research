# Security Research

[Ringo Security](https://github.com/ringosec)'s security research workspace: the process, labs and tooling
behind coordinated vulnerability disclosure work, iterated in public. Every finding, advisory and upstream
fix from this work is credited to Ringo Security.

## What we do

Security research is a standing activity of Ringo Security, run on open-source software:

- **Find:** we review the source of published packages with our own lint rules and AI-assisted reading.
- **Report:** we send maintainers a private report with a minimal reproduction and a suggested fix.
- **Fix:** we offer the patch upstream, and turn what we learn into open-source lint rules.

[`CREDITS.md`](CREDITS.md) lists the published results.

## What we promise

- We test only copies on our own machines and our own labs, never someone else's running system.
- We report privately first, and never name an unfixed finding in public before the disclosure window closes.
- A person approves every report before it is sent, and the report says that we use AI.
- We never sell or trade a finding, and sponsors get no say over them.
- If we get something wrong, we correct it in public, or privately while the finding is still private.

[`AUTHORIZATION.md`](AUTHORIZATION.md) has the full rules, including the policies we work under and how
we use Claude.

## Contents

| Path                                   | What it is                                                                                                                                                |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`protocol-ctf/`](protocol-ctf/)       | Local-only, intentionally vulnerable labs (WebSockets, gRPC, AI agents/MCP) with verified exploits, fixes and writeups. `npm run verify` proves each lab. |
| [`scripts/`](scripts/)                 | The research pipeline: scan, record a finding, report it privately, track the disclosure window, publish.                                                 |
| [`report/`](report/)                   | Turns scan results into an assessment report.                                                                                                             |
| [`presets/`](presets/)                 | The lint rules we scan with, per kind of project.                                                                                                         |
| [`docs/standards/`](docs/standards/)   | How findings map to OWASP, CWE and SOC 2.                                                                                                                 |
| [`AUTHORIZATION.md`](AUTHORIZATION.md) | What we may and may not test, and how we use Claude.                                                                                                      |
| [`SECURITY.md`](SECURITY.md)           | How to report a vulnerability in this repository.                                                                                                         |

Related open-source tooling: [eslint](https://github.com/ofri-peretz/eslint) (security ESLint plugins),
[interlace](https://github.com/ofri-peretz/interlace), [burgee](https://github.com/ofri-peretz/burgee).

## Disclosure policy

Findings are reported privately to maintainers and published here only after a fix ships or the
disclosure window closes. Nothing in this repository targets a live system. See
[`AUTHORIZATION.md`](AUTHORIZATION.md) for the research authorization and the boundaries this
work binds itself to.
Disclosed findings and the fixes we landed upstream are listed in [`CREDITS.md`](CREDITS.md).

## Sponsorship

Ringo Security is open to sponsorship. Sponsors fund the research and the advisories it sends
upstream; they get no say over what is found, reported or published, and no early access to
unreported findings. Write to us through [ringosec](https://github.com/ringosec) to sponsor.

## License

All rights reserved. This repository is public for visibility only; no permission to use, copy,
modify or distribute is granted. See [LICENSE](LICENSE).
