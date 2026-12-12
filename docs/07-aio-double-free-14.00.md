# 07 — Correction: the two-worker `aio_multi_delete` double-free does **not** materialize on 14.00

> **Retraction.** An earlier version of this chapter (and the summaries that
> referenced it in `README` and `06`) claimed that the `aio_multi_delete`
> double-free was *live and firing* on 14.00, and that the only remaining wall was
> *reclaim* of the freed cell. **That conclusion was wrong.** It rested on a
> success signal that turns out to be a false positive. A closer analysis of the
> delete routine's locking discipline — together with a controlled on-device
> experiment described below — shows that the particular model we used (two
> threads racing a delete of the same request, coordinated by a broadcast poll)
> **cannot produce a second free**. There was never a double-freed cell to
> reclaim. This chapter now records *why*, so other researchers do not spend cycles
> on the same artifact.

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

## 7.3 Why a second free cannot happen in this model

The `errs == 0` ambiguity would still leave open the possibility that a second
free *sometimes* happens. Analysis of the delete routine's control flow closes
even that door for the two-worker model.

The delete path, for a given id, is **lock-serialized end to end**:

- it acquires the aio object's **per-object lock**,
- performs the lookup, the free, **and** the clearing of the request slot,
- all while **holding that same lock continuously** — the lock is not dropped
  between "look up the entry" and "null the slot".

So when two threads each call `aio_multi_delete` on the **same id**:

- the first thread takes the lock, frees the object, nulls the slot, releases;
- the second thread then takes the lock, looks up the slot, finds it **already
  null**, takes the already-finalized path (§7.2), and **returns without
  freeing**.

The outcome is a **single free**, deterministically, regardless of who wins. The
"frozen worker" observation from part (2) confirmed only that a thread was
*parked inside the socket close* — not that it later *re-freed* anything. On
resume it walks straight into the already-finalized path.

A broadcast of N workers at one id does not change this: the lock serializes them
all; exactly one frees.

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
freed cell*. Combined with §7.2 and §7.3, the three lines of evidence agree: the
two-worker broadcast model produces one free, not two.

This resolves the "two indistinguishable explanations" left open in the earlier
version of §7.4: candidate #1 — *the second free never materializes* — is the
correct one, and it is now distinguishable, from the lock discipline plus the
instrumented spray, without needing an independent info-leak.

---

## 7.5 What is still true, and what the real window is

- The **bug class is real.** `aio_multi_delete` has no per-request generation
  check on 14.00 (that check is what 14.20 adds). Nothing here walks that back.
- What is false is that the **two-worker, same-id, broadcast-poll** model
  materializes it. It does not — the per-object lock serializes same-id deletes.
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
- The two-worker same-id broadcast model **cannot** produce a double-free: the
  delete path holds the per-object lock continuously across lookup → free → slot
  clear, so concurrent same-id deletes serialize to a single free.
- On-device, a fully-executing reclaim spray (both workers, zero errors) aliased
  **nothing** — the signature of there being no freed cell, as predicted.
- The bug class itself is not patched until 14.20, but reaching it needs a
  suspend landed in the **inner** lock-drop window, not the socket-close point —
  which is where the real, still-open problem sits. Publishing the precise shape
  of this *corrected* wall is the contribution: it saves others from chasing the
  same false positive.
