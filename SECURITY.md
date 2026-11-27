# Security

## Scope

Frutiger² is a research runtime. It loads and executes an unmodified console executable on a Windows host, and it translates that title's GPU work into Direct3D 12 at run time. That shape means some things are in scope and most things are not.

**In scope:**

- A crash or memory-safety fault in *our* code reachable from title-controlled data. The title's files are untrusted input as far as this tree is concerned, and a malformed `.rpf`, shader container or PE image should not be able to corrupt the host.
- An escape from the emulated address space into the host process in a way that was not intended.
- Anything in the build or tooling that would run attacker-controlled code on a developer's machine.

**Out of scope:**

- Vulnerabilities in the title itself, or in anything it talks to over the network.
- Vulnerabilities in the AMD driver, in D3D12, or in Windows.
- Anything that requires the attacker to already control the game directory, the shader cache, or the `VICTORY_*` environment. Those are trusted inputs — if you can set them, you can run code directly.
- Denial of service by configuration. Pointing this at a title it does not support will crash it. That is expected.

## Reporting

Open a [private security advisory](https://github.com/thaqifT/Frutiger2/security/advisories/new) rather than a public issue.

Include the commit you were on, the smallest input that reproduces it, and whether it is reachable from a file the title reads or only from a file you supplied. If it needs a specific build profile, say which.

Expect a reply when there is something worth saying. There is no bounty and no SLA.

## No game files

This repository contains no game code, assets or keys, and none will be accepted. Do not attach dumps, decrypted archives or extracted assets to an issue or an advisory.
