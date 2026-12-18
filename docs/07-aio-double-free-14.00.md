# 07 — Correction: the two-worker `aio_multi_delete` double-free does **not** materialize on 14.00

> **Retraction.** An earlier version of this chapter (and the summaries that
> referenced it in `README` and `06`) claimed that the `aio_multi_delete`
> double-free was *live and firing* on 14.00, and that the only remaining wall was
> *reclaim* of the freed cell. **That conclusion was wrong.** It rested on a
> success signal that turns out to be a false positive. Two controlled on-device
> experiments described below — the two workers on two cores, then forced onto a
> single core — show that the particular model we used (two threads racing a
> delete of the same request, coordinated by a broadcast poll) **does not produce
> a second free**. There was never a double-freed cell to reclaim. This chapter
> now records *why*, so other researchers do not spend cycles on the same
> artifact.
>
> **Note on the mechanism — third and, we believe, final version (2026-12-18).**
> This chapter's explanation of *why* only one free happens has changed twice, and
> both earlier versions were half right. A static reading of the delete path in a
> 13.60 kernel image settles it. The path has **two phases per id**:
>
> 1. **Validation**, under a **shared (read)** lock on the id-table entry: bounds
>    and request-state checks. The lock is then released.
> 2. **Free**, after the entry is **looked up again** and locked **exclusively**.
>
> So "exclusive mutex, briefly dropped" and "shared lock" each described one of
> the two phases. Two same-id deleters can pass validation together; in the free
> phase the second one's lookup finds nothing and it does nothing, leaving its
> per-id result at the default 0.
>
> The earlier text also said the bug class "lives in the drop" and needs only a
> thread parked there. That overstated it: a thread resuming after the gap
> **re-resolves the id**, so the gap by itself yields no second free. Sections
> marked *(superseded)* below are kept for the record and should be read with this
> note. The practical conclusion is unchanged: this model produces one free.
>
> Scope of the evidence: the two-phase structure is read from **13.60**. On 14.00
> we have only behavior, and it matches (both racers report 0 on two cores; the
> loser reports "no such request" on one core).

This write-up remains **documentation-only**: no exploit code, no payloads, no
offset tables, no addresses. It describes a mechanism and a set of on-device
observations at the behavioral level.

---

## 7.1 What was claimed, and what was actually measured

The retracted claim had three parts:

1. a double-free *fires* on 14.00, because the delete call **returned success**
   from both racers and the target id **disappeared** from the request table;
2. the race window was **directly observable** (a frozen worker, still inside the
   socket close, caught roughly half the time);
3. therefore the only wall was **reclaim** — aliasing the freed cell with an
   attacker-controlled allocation.

Parts (2) is true but irrelevant; part (1) is a **false positive**; and because
(1) is false, (3) describes a wall in front of an empty room.

---

## 7.2 Why the success signal is a false positive

`aio_multi_delete(ids, n, errs)` writes a per-id result into `errs`. The code
initialises each `errs[i]` to **0 (success)** at the top of its per-id loop
iteration, *before* it decides what to do with that id.

There is a path — call it the **already-finalized path** — taken when the
request's slot has already been cleared (by a prior delete of the same id). On
that path the routine simply **skips the free and falls through** without writing
an error code. The default `0` stands.

Consequence: a deleter that does **nothing** — because another deleter already
finalized the slot — returns `errs[id] == 0`, **identical** to the deleter that
actually performed the free. "Both racers returned 0" therefore does **not** mean
"both freed." It is fully consistent with "one freed, one no-op'd." The target id
disappearing from the table likewise only requires **one** of the two to finalize
the slot. Neither signal distinguishes one free from two.

This is the single measurement error the whole retracted conclusion rested on.

---

## 7.3 Why a second free does not happen **in this model** *(lock description superseded — see the note at the top)*

The `errs == 0` ambiguity would still leave open the possibility that a second
free *sometimes* happens. The reason it does not, for our two-worker model, is
**not** the lock — contrary to the first version of this chapter.

**What the lock is, and where it lifts.** The lock taken on the delete path is an
**exclusive** mutex — one holder at a time — so the locking discipline **does**
serialize concurrent same-id deleters for as long as it is held. It is **not**
held continuously, though: the path **drops and reacquires** it around an inner
step it cannot perform while holding it. Those brief drops are the only moments
the serialization lifts, and they are exactly where the bug class stays reachable
in principle — consistent with the Lapse family triggering it on earlier
firmware. Two explanations are both wrong: one that leans on a *shared* lock (the
mutex is exclusive), and one that claims the exclusive mutex forbids the bug
outright (it is dropped mid-path).

**What actually bounds our model to one free** is the **absence of a worker
suspended inside the vulnerable window** at the moment the other acts. We checked
this on-device with two complementary models:

- **Two workers on two cores (parallel).** A broadcast releases both into the
  delete at once. Neither is parked *inside* the window when the other runs; the
  observed outcome is a single free, and — per §7.2 — both still report
  `errs == 0`, which is the false positive, not a second free.
- **Two workers pinned to one core (forced interleave).** With both on the same
  core, the scheduler runs them **sequentially**: the first deleter completes the
  finalize (free + slot clear), and the second, finding the slot already cleared,
  returns a **"no such request"** result instead of re-freeing. Still a single
  free — and here the loser's return code is **no longer the ambiguous `0`**, so
  the serialization is directly visible rather than inferred.

Both models converge from opposite directions: two-core parallelism is too coarse
to land one worker inside the other's window, and co-locating the workers on one
core merely serializes them, leaving no window to interleave at. The "frozen
worker" observation from part (2) confirmed only that a thread was *parked inside
the socket close* — not that it later *re-freed* anything; on resume it walks
straight into the already-finalized path.

---

## 7.4 On-device confirmation

The analysis predicts: **however perfectly the reclaim machinery runs, it will
alias nothing, because nothing was double-freed.** That prediction was tested
directly.

We instrumented the race so that the reclaim spray fires **from inside each
worker**, immediately after its delete, and reports whether every spray call
actually executed. In the decisive run:

- **both** workers reported their full spray batch executed with **zero errors**
  (every allocation call returned success, on both workers);
- the surrounding plumbing (the setup and readback calls) also returned success;
- and yet the alias detector stayed at **zero** — not one of the sprayed
  allocations ever read another's marker.

A working reclaim spray that catches *nothing* is exactly the signature of *no
freed cell*. A second, independent run — the single-core interleave of §7.3 —
agrees from a different angle: there the losing deleter returns a **"no such
request"** code, the unambiguous fingerprint of a slot already finalized by the
winner, i.e. one free. Combined with §7.2 and §7.3, the lines of evidence agree:
the two-worker broadcast model produces one free, not two.

This resolves the "two indistinguishable explanations" left open in the earlier
version of §7.4: candidate #1 — *the second free never materializes in this
model* — is the correct one, and it is now distinguishable, from the instrumented
spray plus the single-core return code, without needing an independent info-leak.

---

## 7.5 What is still true, and what the real window is *(partly superseded)*

- **The 14.20 claim is unverified by us.** Earlier versions said flatly that
  `aio_multi_delete` "has no per-request generation check on 14.00 (that check is
  what 14.20 adds)". That came from public reports, not from a 14.20 or 14.00
  image we have read. Treat it as *claimed*, not *demonstrated*. Whether the bug
  class is open on 14.00 is therefore an open question, not an established fact.
- What is false is that the **two-worker, same-id, broadcast-poll** model
  materializes it. The lock is an **exclusive** mutex and serializes deleters
  while held — but it is **dropped** around an inner step, so it does not, on its
  own, forbid the bug class. Our model yields one free because it never lands a
  worker **suspended inside** that inner drop, confirmed on two cores and on one
  core alike.
- The genuine TOCTOU window the Lapse family relies on is **narrower and
  internal**: the lock *is* dropped and reacquired around an inner processing step
  partway through the path, not around the socket close this model targeted.
  Exploiting it means catching a thread **sleeping inside that inner window** —
  a different and harder suspend target than "parked in socket close." That
  remains open, and is the honest location of the wall.

---

## 7.6 Bottom line

- The earlier "double-free is **live and firing** on 14.00, blocked only at
  reclaim" conclusion is **retracted**. It was an artifact of a success code
  (`errs == 0`) that the already-finalized path returns for a deleter that did
  nothing.
- The two-worker same-id broadcast model **does not** produce a double-free. The
  delete-path lock is an **exclusive** mutex, so it serializes deleters while
  held; it is briefly **dropped** around an inner step, and that drop — not a
  shared lock — is the only place the bug class lives. The model never suspends a
  worker **inside** that drop, so it serializes end to end. Tested two ways: two
  cores (both report the false-positive `0`) and one core (the loser returns "no
  such request"); both yield a single free.
- On-device, a fully-executing reclaim spray (both workers, zero errors) aliased
  **nothing** — the signature of there being no freed cell, as predicted.
- Correction to the two bullets above: per the note at the top, validation runs
  under a shared lock and the free under an exclusive one after a fresh lookup. A
  thread that resumes after the gap re-resolves the id and finds nothing, so a
  suspend in the gap is **not sufficient** on its own.
- "Not patched until 14.20" is a public report we have not verified.
- A practical note for anyone reproducing this: the **syscall return value** only
  reflects whether the results were copied out. The per-id outcome is in `errs[]`.
  "The second delete returned 0" says nothing until `errs[]` is read, and even a 0
  there is ambiguous (§7.2).
- Publishing the precise shape of this *corrected* wall is the contribution: it
  saves others from chasing the same false positive.
