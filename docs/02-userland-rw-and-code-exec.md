# 02 — Userland Read/Write, ASLR Defeat, and Native Code Execution

This stage is **fully solved and reliable** on firmware 14.00. It is described at
the methodology level; working offsets and exploit source are intentionally not
included.

## 2.1 Arbitrary read/write in the browser

The read/write primitive is built from a WebKit use-after-free in the font path
(a CSSFontFace lifetime bug), escalated to a type-confusion over a real
`TypedArray`. The escalation sequence, at a high level:

1. Trigger the UAF and reclaim the freed object through an externally-driven
   write path (adding a font via the public `document.fonts` API), so attacker
   data lands in the freed slot without relying on a controlled-free primitive
   (on 14.00 the controlled-free path is a no-op; the external-write path works).
2. Groom two oversized objects so that one object's backing store overlaps a
   second object's inline fields.
3. Corrupt the `m_vector` and `m_length` of a **real** `Uint32Array`. Writing a
   fake TypedArray into auxiliary memory does **not** work on 14.00 — the
   corruption has to target the vector of a genuine TypedArray.

The result is a reusable `read64(addr)` / `write64(addr, value)` over the full
userland address space the process can access (see the XOM caveat in `05`).

Note on reliability: a clean restore of the corrupted object's indexing header is
required after use, or the process hangs on the next garbage-collection/teardown.
With the restore in place, the primitive is repeatable without a reboot.

## 2.2 ASLR defeat (addressing)

From a single leaked code pointer, the WebKit module base is recovered as a fixed
numeric delta (the delta between a known object field and the module base is
stable across boots). This yields the base of the browser's main module, and from
it every needed address is *computed* rather than scanned — necessary because
code pages are execute-only and cannot be read.

This is the step the parallel public 14.00 effort reports as missing. With the
base known, the chain can locate its own ROP gadgets and native functions.

## 2.3 Native code execution on an independent chain

A set of register-control gadgets and a stack-pivot gadget (all module-relative)
are used to build a ROP chain that:

- pivots the stack into an attacker-controlled buffer at a captured RSP;
- sets up syscall arguments and invokes the libkernel syscall wrapper;
- stores results back into the buffer for the JavaScript side to read.

Two harness rules proved essential and are worth sharing, because getting them
wrong produces silent hangs rather than crashes:

- **The trigger that fires the ROP must execute at the same stack depth as the
  RSP capture.** Firing it from inside a nested JS function creates a new frame,
  so the captured RSP no longer matches and the pivot restores the wrong stack —
  the chain hangs. A `for`-loop body does **not** create a new frame, so
  "trigger in a loop" is safe.
- **A faulting syscall on the hijacked main thread hangs the page** (the libc
  wrapper's error path runs on a corrupted thread state). Running the same
  syscall on a fresh thread returns cleanly instead (see `04`).

With these in place, native syscalls (e.g. `getpid`, `getuid`) execute and return
to JavaScript cleanly, and the primitive is reusable within a single page. This
is full userland code execution on an independent chain — no third-party runtime
is present at execution time.

## 2.4 Ceiling of this stage

The userland ceiling is `uid=1` inside the WebContent sandbox. Everything above
that requires a kernel bug; this stage does not cross the userland/kernel
boundary. See `06` for why that boundary currently cannot be crossed from here.
