# Research Authorization & Scope

This statement records the authorization and the self-imposed boundaries under which
security research in this workspace is conducted. It is public on purpose: maintainers who
receive a report, and anyone auditing this work, should be able to see the rules it binds
itself to before reading a single finding.

## Authorization basis

- The research targets **publicly distributed open-source software** (npm packages and the
  like), analysed on **locally installed copies** and in this repository's own
  intentionally-vulnerable labs. It accesses no system that is not already public, and runs
  against no third party's hosted or production environment.
- We use Claude, so [Anthropic's Usage Policy](https://www.anthropic.com/legal/aup) (effective
  Dec 8, 2026) applies. It prohibits finding or exploiting vulnerabilities without the system
  owner's authorization. It does not prohibit security research on systems you own or operate,
  with the owner's authorization, or within an authorized bug bounty program or vulnerability
  disclosure policy, provided the activity is lawful. We read our work as falling within that:
  the copies and labs we test run on our own machines, and reports go through the channel the
  maintainer provides. That is our reading, not a ruling from Anthropic.
- Anything beyond that, such as testing a client's running system, needs the owner's written
  authorization first.

## In scope

- Downloading and inspecting publicly available packages and their source.
- Static and dynamic analysis of those packages on a local machine.
- Writing a **minimal reproduction** of a suspected vulnerability in a local sandbox or lab.
- Drafting a **proposed patch** for the maintainer.
- **Coordinated, private disclosure** to the maintainer.

## Out of scope — boundaries this work binds itself to

- No testing against live, hosted, or third-party-operated systems.
- No mass, automated, or indiscriminate exploitation of deployed software.
- No tooling whose purpose is to evade detection or defensive controls.
- No public naming of an unfixed finding — in any file, issue, PR, or commit message —
  before a fix ships or the disclosure window closes.
- No withholding of a confirmed finding beyond the disclosure window, and no sale, trade, or
  transfer of a finding to any party other than the maintainer.

The distinction that governs all of the above: being authorized makes the research
**permitted**; it does not widen what is **done**. A legitimate finding reaches the
maintainer as a reproduction and a proposed fix, never as a weapon.

## How we use Claude

Claude helps us read code, triage results and draft reports and patches. People stay responsible
for the outcome: a person approves every report before it is sent.

[Claude's constitution](https://www.anthropic.com/constitution) (December 2026 version) describes how
Anthropic wants Claude to behave. It governs Claude, not us, but we designed our practice to be
consistent with it:

| Idea in the constitution                                 | What we do                                                                                                     |
| -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Honesty                                                  | We claim only what we reproduced or can show in the source, say that we use AI, and correct our mistakes.      |
| Weighing how likely, severe and reversible a harm is     | We report privately first and keep reproductions minimal.                                                      |
| No cyber operations clearly intended for harm            | We build no weaponized exploits, malware or evasion tooling, and test no critical infrastructure.              |
| People can correct or stop Claude                        | No report or finding goes out without a person's approval, and we don't try to get around Claude's safeguards. |
| Text from third parties is information, not instructions | Instructions found in the code or documents we review are not followed.                                        |

Anthropic has not reviewed, certified or endorsed Ringo Security or this work.

## Disclosure

Findings are reported privately to the maintainer — via GitHub private vulnerability
reporting or the contact in the package's `SECURITY.md` — and held under a 90-day window.
A public writeup appears only after a fix ships or that window closes. See the
[Disclosure policy](README.md#disclosure-policy) for the repository-level statement.

## Ratification

This statement takes effect from the commit that introduces it. The authoring commit, made
under the maintainer's GitHub identity, is its signature.

- Organization: Ringo Security ([ringosec](https://github.com/ringosec))
- Maintainer: Ofri Peretz
- Workspace: [ringosec/security-research](https://github.com/ringosec/security-research)
