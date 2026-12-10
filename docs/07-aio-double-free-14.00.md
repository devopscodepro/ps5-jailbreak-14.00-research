# 07 — The `aio_multi_delete` Double-Free Is Live on 14.00

> **Correction to `06` (§6.2.1).** The earlier conclusion — "the known `aio` bugs
> are patched in 14.00" — is only partly true. The `aio_multi_wait` UAF (Relapse)
> is closed. A **different** `aio` bug, the **double-free in `aio_multi_delete`**
> (the Lapse / Prolapse family), is **not** patched on 14.00. It was patched only
> in **14.20** (addition of a per-request generation check). This chapter records
> that the bug is reachable and firing on 14.00, and maps the barrier that stops
> it short of a kernel read/write.

This write-up remains **documentation-only**: no exploit code, no payloads, and no
offset tables. It describes a mechanism and a set of on-device observations so
other researchers can compare notes.

---

## 7.1 Why this is new

The public position for 14.00 is "known kernel bugs are patched." That is correct
for the Relapse `aio_multi_wait` UAF. It is **not** correct for the
`aio_multi_delete` double-free: on 14.00 there is **no per-request generation
check** before the delete path frees, so the time-of-check/time-of-use window that
the Lapse family exploits is still open. The patch landed in 14.20.

Net increment over the public scene and over `06` of this repo: the bug class is
**not** fully closed on 14.00, and a live double-free can be produced from the
WebContent sandbox.

---

## 7.2 The mechanism (black-box view)

`aio_multi_delete(ids, n, errs)` resolves each id in two phases:

1. **Lookup #1 under lock** — marks the request, then **unlocks**.
2. **Lookup #2 under a fresh lock** — performs the actual free (and, at the end of
   the path, zeroes the request slots).

The free path, mid-way, drops the last user reference on the request's socket,
which enters a close/teardown that can **block** (widened by `SO_LINGER`). The
object's backing allocations (`info`, `reqs`) are freed **after** that blocking
point, not before it.

The race, as exercised here:

- A **worker thread** is driven into `aio_multi_delete` and **frozen alive**
  inside the blocking socket-close, *before* the slot has been finalized, using a
  thread **suspend** primitive. (Freezing the thread *alive mid-syscall* — rather
  than letting the free complete in microseconds — is the part that makes the
  window controllable.)
- The **main thread** then calls `aio_multi_delete` on the same id. It passes the
  state check, proceeds, and frees the object.
- The worker is **resumed**; it continues out of the socket-close toward its own
  free of the same object.

The intent is two frees of one object. Whether the second free actually
materializes is the crux — see §7.4.

### On-device confirmation of the window

The frozen-worker condition is **directly observable** and reproducible:

- a poll of the in-flight request returns **"still in progress"** rather than the
  "no such request" error you get once the worker has finished, and
- the socket is still in an **established/live** TCP state,

whenever the suspend lands inside the close. In runs where the suspend loses the
race, the opposite signals appear (worker already done, request gone). The
heuristic cleanly separates the two outcomes, and across many runs the window is
caught roughly half the time. The double-free delete itself returns success and
the target id disappears from the request table.

So: **the bug is reachable, the window is real, and the delete-side effect fires.**

---

## 7.3 The reclaim barrier (the honest wall)

A double-free is only useful if the freed cell can be **reclaimed** by an
attacker-controlled allocation and then aliased. This is where the chain — and, as
far as public notes go, the **whole 14.00 scene** — stops.

We attempted reclaim with an `IPV6_RTHDR` socket-option spray (a standard,
size-controllable kernel allocation with a readback path) and a marker-based
alias detector (two sockets sharing one cell would read each other's markers).
The detector stayed silent across **every** axis we varied:

| Axis varied | Result |
|---|---|
| Allocation size-class (matched to `info`, to `reqs` small, to `reqs` large) | no alias |
| CPU affinity (worker and sprayer pinned to the **same** core) | no alias |
| Ordering — spray **after** both frees, vs. spray-between (occupy, free-under, re-spray) | no alias |
| Heap freshness (cold-booted console, first run) | no alias |
| Behavioral probe (re-poll the freed id vs. a pre-race baseline) | freed id gone; no reuse visible |

Reclaim was **not** achieved in any configuration.

---

## 7.4 Two remaining explanations (indistinguishable without a leak)

The silence has two candidate causes, and they cannot be separated from a
black-box position:

1. **The second free never materializes.** On resume, the worker may observe the
   object already finalized by the main thread's free and skip its own free. Then
   there is only **one** free, one allocation reclaims the cell, and no alias is
   possible — exactly what the detector reports. The window heuristic verifies the
   worker was *frozen*, not that it *re-freed*.
2. **The cell is immediately re-taken** by an internal allocation the worker makes
   on its way out (socket-close completion, thread teardown) before the spray
   runs.

Distinguishing these needs either a **kernel info-leak** to observe the freed
cell's state directly (a chicken-and-egg problem: that leak is roughly what a
working reclaim would provide), or a **decrypted kernel** to trace the worker's
delete path against the main thread's and prove whether the second free executes.
This is the same decrypted-kernel catch-22 described in `06`.

---

## 7.5 Bottom line

- The `aio_multi_delete` double-free is **live on 14.00** (patched 14.20), which
  corrects the "all `aio` bugs patched" framing.
- The bug is **reachable and fires** from the sandbox; the race window is
  controllable and directly observable.
- **Reclaim is the wall** — not the bug, not tooling. It was tested exhaustively
  (size-class, per-CPU, ordering including free-under, fresh heap, behavioral) and
  did not yield an alias.
- This localizes the exact open problem for 14.00: **reclaim of the double-freed
  `aio` cell**, which needs either an independent info-leak or a decrypted kernel
  to resolve. Publishing the precise shape of this wall is the contribution — so
  that whoever supplies a reclaim primitive (or the kernel binary) knows exactly
  where it plugs in.
