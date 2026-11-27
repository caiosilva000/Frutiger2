# Contributing

Frutiger² is one person's RDNA2 tuning branch, published so the numbers and the dead ends are on the record. It is not a general-purpose project with a roadmap, and it does not promise to review everything that arrives.

That said, a report that changes a conclusion is genuinely useful. A report that says "it crashed" is not.

## Before you open an issue

- **Read [FRUTIGER2.md](FRUTIGER2.md) and [docs/findings.md](docs/findings.md).** Most of the levers have already been run and closed with numbers.
- **Search the closed issues.** The interesting failures here have all happened once already.
- **This repository ships no game files.** Nothing here will help you obtain the title, and issues asking for them are closed without comment.

## What makes a report useful

Give the run, not the conclusion.

```
Build      : release | diag + diagnostics
GPU / driver: RX 6800, 32.0.21045.29003
Knobs      : every VICTORY_* you set, and how
Run        : .\run2.ps1 -Tag x -Seconds 300 -More '...'
Symptom    : what the title bar said, second by second
Evidence   : the tail of log-x.err.txt, and looks\x\fps.txt
```

`log-<tag>.err.txt` is the one that matters — tracing goes to stderr, not to `.txt`. Attach the last few hundred lines around the failure, not the whole file.

If the failure is a device removal, include the exact HRESULT. `0x887A0007` (reset), `0x887A0005` (removed) and `0x887A0006` (hung) are three different faults and they have three different causes.

## What gets closed

- Reports with no log.
- Reports that change three things at once and ask which one helped.
- "It's slow" with no `fps.txt` window.
- Anything about the lighting or colour path. **It is correct and it stays that way.** Changes there are not accepted.
- Requests to work around the title's own online services, DRM or account flow.

## Pull requests

Small, evidenced, one thing. A patch that changes behaviour without a measurement attached will be read and then sat on.

Match the surrounding code: comments explain *why*, not *what*; every constant that comes from the world gets named and explained; no `unwrap()` on anything that can fail at runtime; bounded loops over anything the title controls.

```
git -c user.name='...' -c user.email='...' commit -m "gpu: what changed and what it measured"
```

Commit subjects are lowercase, prefixed by area (`gpu:`, `hle:`, `docs:`, `repo:`), and say what the change measured if it measured anything.

## Licence

By contributing you agree your work is licensed **GPL-3.0-or-later**, the same as the tree.
