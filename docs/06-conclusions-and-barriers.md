# 06 — Conclusions and Structural Barriers

## 6.1 Where this research ends

On firmware 14.00, from the WebContent sandbox, this research:

- ✅ solves the **userland** stage completely (arbitrary R/W, ASLR defeat, native
  code execution on an independent chain);
- ✅ demonstrates a live **kernel KASLR leak** (the addressing half of a kernel
  exploit);
- ✅ produces a full **custom-syscall reachability map**;
- ❌ does **not** find a kernel memory-corruption bug (the known `aio` bugs are
  patched in 14.00);
- ❌ confirms that **XOM** blocks reading native code at runtime.

Net: the chain is one primitive short of kernel — a memory-corruption bug plus
14.00 kernel offsets — and that primitive is gated behind barriers shared by the
entire scene.

## 6.2 The four structural barriers

A new 14.00 kernel bug from this black-box position runs into four walls, each of
which is a scene-wide problem, not a tooling limitation:

1. **Known bugs are *partly* patched.** The public Relapse kernel bug
   (`aio_multi_wait` UAF) is closed in 14.00. The `aio_multi_delete` double-free
   (Lapse / Prolapse family) is a **different** bug, and its per-request
   generation check is not added until 14.20 — so the bug *class* is not fully
   closed on 14.00. **However**, the straightforward two-thread, same-id race we
   tried does **not** materialize a double-free — though not for the reason an
   intermediate retraction gave. The lock on that path is an **exclusive** mutex,
   so it *does* serialize the deleters while held; but it is briefly **dropped**
   around an inner step, and that drop — not a shared lock — is where the bug
   class stays reachable in principle. What bounds our model to one free is that
   it never suspends a worker **inside** that drop. See
   [`07-aio-double-free-14.00.md`](07-aio-double-free-14.00.md) — which **retracts**
   the earlier "double-free is live and blocked only at reclaim" claim (and
   corrects the lock-serialization explanation) — for the false-positive success
   signal and the two on-device confirmations (two cores, and one core where the
   loser returns "no such request"). Reaching the real window needs a suspend
   landed in an *inner* lock-drop step, not the socket close that model targeted.
2. **Blind fuzzing needs signatures.** The reachable custom dispatchers
   (blockpool, namedobj, …) take pointer/struct arguments whose layout is not
   public; without correct signatures they cannot even be called meaningfully, let
   alone fuzzed.
3. **Signatures from runtime are blocked by XOM.** The libkernel wrappers that
   encode those signatures are execute-only and cannot be read (`05`).
4. **Signatures/offsets from a binary need a decrypted kernel.** No public
   decrypted 14.00 kernel exists; firmware is encrypted, and a 14.00 console
   cannot extract the key to decrypt its own firmware (that requires a jailbroken
   console on an older firmware). This is the catch-22 the whole scene faces.

## 6.3 What a 14.00 kernel exploit still needs

Concretely, to turn the half-chain here into a full kernel exploit:

- **A memory-corruption bug** reachable from the sandbox (kernel UAF /
  overflow / type confusion), *and*
- **14.00 kernel offsets** to weaponize it (return-site offset to pair with the
  KASLR leak here, plus the structure offsets a given bug needs).

Both are gated on obtaining a **decrypted 14.00 kernel** for static analysis — or
on someone publishing a 14.00 kernel bug with its offsets.

## 6.4 Tractable paths forward (for anyone picking this up)

- **Static analysis on the public 13.60 kernel dump.** A public 13.60 kernel dump
  exists. Kernel structure changes little between 13.60 and 14.00, so a bug found
  statically on 13.60 can be checked against this live 14.00 chain (which already
  has userland R/W + a KASLR leak) and re-anchored. This is a route to white-box
  analysis **without** a second console.
- **A second console on an exploitable firmware** (≤ 13.60) to produce a fresh
  kernel dump and, potentially, to pursue firmware-key extraction for decrypting
  newer PUPs. Note the community finding that the PUP container key alone is
  "necessary but not sufficient" — the extracted kernel image remained opaque,
  implying at least one further decryption layer.
- **Combining complementary public work.** Parallel 14.00 browser research has a
  userland R/W but **no** code leak; this research has the code/KASLR leak. The
  missing pieces are complementary.

## 6.5 Honest bottom line

This is the real 14.00 frontier: the userland stage is a solved problem and a
kernel KASLR leak works, which is ahead of what the public scene has shown for
14.00. But a self-sufficient kernel exploit from a black-box WebContent position,
**without a decrypted kernel**, is not reachable — the same barrier the whole
scene is standing on. The value of publishing this is to contribute the solved
half (userland exec + addressing + surface map) so that whoever supplies the
missing half (a kernel bug + offsets) can complete the chain faster.
