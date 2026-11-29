# The Neptune line

Notes on the other branches of this tree, what each one carries, and what is
worth reading against our own numbers. Written 2026-11-29. None of it is code
we have taken; this is a map, not a merge.

Our tree is `Belobug/VIctory-Belobug-AMD` at `4eb6cfd`. The Neptune line is a
different descendant of the same `Marvisak/VIctory` root, and it has been
worked in directions we have not gone.

---

## Neptune (VIctory Edit.)

The original, by **Traffic** and **imgone**. Not published as its own
repository as far as we can find; it exists as the base the ports below carry,
and is credited in each of them.

---

## `zm0kiemedia/Neptune_VI` — the port

<https://github.com/zm0kiemedia/Neptune_VI>

| | |
|---|---|
| Language | Rust |
| Licence | GPL-3.0 |
| Stars / forks | 309 / 77 |
| Created | 2026-11-25 |
| Last push | 2026-11-26 |
| Default branch | `main` @ `b900c646` |
| Releases | none — build it |

Runs the Xbox Series build of the title on Windows. Retuned by **zm0kie** for a
Ryzen 7 9800X3D and an RTX 5070 Ti.

### The finding

Upstream froze the GPU immediately before the first gameplay scene. Not a
driver fault and not a TDR — **the title's indirect draw arguments run
unchecked, and some of them hold garbage.** The GPU is handed a draw whose
arguments are nonsense and it stops.

Their fix is not to check every draw. It is to sanitize the argument records
**once, right after the GPU work that writes them**, and then let the draws run
raw. A broken record becomes an empty draw instead of a hung GPU.

```
VICTORY_CLAMP_AFTER_WRITER=1     sanitize once, after the writer
VICTORY_INDIRECT_RAW=3           the record is trusted from then on
```

Measured on their machine at one save: **4.6 fps with per-draw checks, 8.4 fps
with sanitize-once.** Same correctness, roughly double the frame rate.

This matters to us because it is a second, independent explanation for a device
that stops mid-run, and it is not the explanation we landed on. Ours was
concurrency in the host layers (`VICTORY_RELAY` / `VICTORY_RELAY_COPY` off, 300 s
clean). Theirs is malformed draw arguments. Both produce "the device went away";
they are not the same fault, and we have not tested whether ours is also theirs.

### Also in it

- **Black sky frames** — a replaced texture kept showing until its new version
  was uploaded. Fixed by holding stale slots until they are replaced.
- **Water physics** — the ocean's height maps are copied back into title memory,
  so boats float and swimming works. `-NoOcean` turns it off.
- **`-Ram32`** — shrinks the list pool, the texture staging and the card copies
  for 32 GB machines. Upstream was tuned on 64 GB. Directly relevant to us: we
  have 31.9 GiB.
- **An overlay** (`F10`) with fps, frame time, 30-second high/low/average, draws
  per frame, CPU and GPU load, RAM and VRAM.

### The catch

**Tested on NVIDIA only, one machine.** Their own troubleshooting table says a
crash in `amdxc64.dll` is an AMD driver problem and to *"use an AMD-focused
fork."* On an RX 6800 this is not the build to run. The ideas are still worth
reading.

---

## `clankenjoyer/neptune-fps` — the frame-time work

<https://github.com/clankenjoyer/neptune-fps>

Neptune VI with a copy-back redesign on top. Four changes, all in what the
launcher turns on by default:

| | Their default | Back to stock |
|---|---|---|
| Copy-back | lazy, on demand, with fault tracking of written pages — replaces the fetch queue and the quiet-back | `-StockCopies` |
| In-place memory | `auto` — only over a fast PCIe link, otherwise data stays on the card | `-InPlace off` / `-InPlace on` |
| Draw calls | translated on their own threads (`VICTORY_THIN`) | `-NoThin` |
| Indirect clamps | sanitized after their writers, batched in windows | `-NoClampAfterWriter`, `-NoClampBatch` |

Measured on a 4-core machine with an RTX A4500: **170–220 ms frames became
90–125 ms**; copies went from 32–39 ms to 7–13 ms.

**This is the closest thing in the ecosystem to our copy-back problem.** Our
`docs/findings.md` has copy-back at 24.7 ms a frame after the 4 MiB → 1 MiB
card-buffer floor change, down from 43.4. They are attacking the same line from
the other end — fault-tracked lazy copies instead of a fixed fetch queue. Worth
reading before we write anything else in that area.

---

## `ToLIManl/VIctory-Hydra` — the merge

<https://github.com/ToLIManl/VIctory-Hydra>

A unification branch that adapts cool_fox, Neptune_VI, fxceless and Vice-Tay
into one tree and A/B benchmarks each change on RTX hardware. Claims
21.7–22.8 base fps, 43–48 with FSR 3 frame generation. Self-described as early
and not ready for a full playthrough.

Their methodology is the same shape as ours — one lever at a time, measured over
a window, kept or dropped on the number — which is why their figures are worth
comparing against ours even though the hardware is different.

---

## The rest

| Repo | Stars | What |
|---|---|---|
| `Dolberthi/neptune-dolberth-nvidia-8gb` | 31 | Neptune tuned for NVIDIA 8 GB / 16 GB RAM |
| `nebb31/ProjectNeptuneVI` | 23 | Another Neptune VI port, active 2026-11-28 |

---

## What we might take

Ordered by how much it would change our numbers, not by how easy it is.

1. **The indirect-draw finding.** Our device removals were closed on evidence —
   the relay's send-ahead, 300 s clean, repeatable. But we never tested whether
   any of the draws we submit carry garbage arguments. A sanitize-once pass is
   cheap to measure and would either confirm our conclusion or complicate it.
   This is a diagnostic, not a patch.
2. **Lazy copy-back.** 24.7 ms a frame is our second-largest single line after
   the card's own submission time. Their approach removes the fetch queue
   entirely and copies on fault. That is a real architectural difference, not a
   knob.
3. **`-Ram32`'s staging sizes.** We have 31.9 GiB, not 64. Their 32 GB profile
   is a starting point for the list pool and texture staging numbers we have
   never tuned for this machine.

Everything else in the Neptune line is either NVIDIA-specific or already
superseded by what we have measured and closed.

---

## Credit

Neptune is **Traffic** and **imgone**. The ports are **zm0kie**,
**clankenjoyer**, **Dolberthi**, **nebb31** and **ToLIManl**. The tree they all
sit on is **Marvisak/VIctory**. None of their code is in this repository; this
is a reading list.
