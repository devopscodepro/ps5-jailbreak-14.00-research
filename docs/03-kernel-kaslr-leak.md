# 03 — Kernel KASLR Info-Leak

This is the main increment over the parallel public 14.00 browser research: a
working **kernel** information leak that returns a kernel `.text` pointer from the
WebContent sandbox, and proves KASLR is enabled on 14.00.

## 3.1 Technique

The leak reuses the routing-socket out-of-bounds read known from the public
Relapse work (an oversized `RTA_AUTHOR` region in an `RTM_GET` routing message),
reachable with syscalls available to the sandbox:

1. Enumerate interfaces to obtain an interface address.
2. Open a raw routing socket (`AF_ROUTE`, `SOCK_RAW`) and set a receive timeout.
3. Write an `RTM_GET` message whose address bitmask includes an **oversized
   `RTA_AUTHOR`** entry (an address structure with an inflated length and a
   mismatched family), alongside a destination entry.
4. `recvfrom` the reply and walk the returned address structures by cursor; the
   oversized author region causes the kernel to copy back adjacent memory.
5. Read the 64-bit values inside that region (see 3.4 for what they are).

This is an **offset-free** leak in the sense that it does not depend on any
14.00-specific kernel offset table — the only parsing is of the reply's own
layout. It performs **no race and no free**, so it is safe to run repeatedly.

## 3.2 Result and what it proves

- The leaked 64-bit value is a kernel `.text` return-site pointer. Its low 16 bits
  are **stable across boots** (an ASLR-invariant return site), while the upper
  bits **change on every cold boot**.
- Observed across reboots: the same low-16 value with different upper bits. That
  difference is exactly the KASLR slide.

Conclusions:

- **KASLR is enabled on 14.00** (the base slides per boot). Any kernel exploit
  must therefore leak or compute the slide — a static offset table alone is not
  enough.
- This leak **provides that slide**. Combined with one known address inside the
  kernel image, it localizes the kernel. The best such anchor turned out not to
  be a return site at all — see 3.5.

## 3.3 Why this matters for the overall chain

A kernel write/corruption primitive, when one is found, needs a target address in
the (randomized) kernel. The public scene's chains that assume a kernel bug still
need a KASLR leak to aim it. This leak is that missing piece, demonstrated live on
14.00. It is one half of the two things a kernel exploit needs:

- ✅ **Where** (this leak — addressing the kernel), and
- ❌ **What** (a memory-corruption bug — not found; see `06`).

## 3.4 What the leaked region actually contains

*Added 2026-12-18.* The first version of this chapter described the leak as "a
kernel `.text` pointer". That undersold it and was partly wrong about which
values are code.

The over-read returns a slice of the **kernel stack**: saved registers and return
addresses of the frames that were live while the reply was built. On 14.00 our
probe sees four values that point into the kernel image. Their mutual distances
are identical on every boot, and only two of them can be code:

| Value | What it is | How we know |
|---|---|---|
| two of the four | return addresses (`.text`) | each sits directly above a saved frame pointer |
| one | a pointer into kernel **data**, held in a local structure of the callee | its distance to the others exceeds the size of `.text` |
| one | **the address of `__stack_chk_guard`**, sitting in a saved callee-saved register slot | see 3.5 |

*Demonstrated by us:* the four image pointers, their boot-invariant distances and
low 16 bits, on two cold boots of 14.00 (several runs each).

*Demonstrated by others, not yet captured by our own probe:* raw replies published
by an independent 14.00 bench (five cold boots, see 3.6) show that the same slice
also carries **kernel heap pointers** (saved registers of the routing code),
**kernel stack addresses** (saved frame pointers) and the **stack canary value**
itself, repeated in several frames. Our probe only logged values that point into
the kernel image, so we have not independently recorded those slots; a later
attempt to re-capture the full slice failed for unrelated reasons (the userland
stage did not reach a stable native-call state in that session).

If that reading holds, the leak is more than an addressing primitive: it also
discloses heap addresses and defeats the stack protector for the leaking thread.
It remains **read-only**. It is not a kernel read primitive and gives no write.

## 3.5 The anchor: `__stack_chk_guard`, not a return site

The routing-socket output routine loads the address of `__stack_chk_guard` into a
callee-saved register in its prologue and keeps it there. The function it calls
pushes that register, and the pushed copy is inside the leaked slice.

We verified the mechanism by static reading of a **13.60** kernel image (the
public live-RAM reconstruction): the prologue of the routing output routine does
exactly this, the page offset of the guard's address there equals the low bits of
the value leaked on 14.00, and the address is referenced from thousands of
function prologues, which identifies it beyond doubt.

Why this matters:

- `__stack_chk_guard` is a single global in the kernel image. Its offset from the
  image base is fixed for a given build, so **one leaked value yields the slide**.
  No fingerprint of several return sites is needed.
- An earlier internal conclusion of ours — "the slide cannot be resolved from this
  leak without a 14.00 kernel, because only two of the four values are code" — was
  wrong in its inference. The observation was right; the non-code value is the
  better anchor.

*Claimed by others, unverified by us:* two independent groups report the same
unslid address for the guard from two different kernel images (a 14.22 image and
a pre-release 14.00 image), which would make the anchor stable across 14.00–14.22.
We hold neither image. On 13.60 the guard sits at a different offset, so the value
cannot be carried over from 13.60.

No numeric offsets are given here, by repository policy; they are published by the
groups referenced in 3.6.

## 3.6 Independent confirmation

- An independent retail 14.00 bench (`sanechkin79`) published raw request and reply
  bytes for five cold boots in
  [ZigZagBoi1/V14.00-v14.23-Research#357](https://github.com/ZigZagBoi1/V14.00-v14.23-Research/issues/357).
  The four image pointers sit in the same relative positions, with the same low
  16 bits and the same mutual distances as in our runs. Same over-read, same
  frames.
- The same thread records the leak on **14.10** with identical low bits and
  distances. That answers one of the questions in our issue #1: the leak holds on
  14.10.
- A stack-overflow fix in the same routing code (reported by that group as applied
  in the 14.00 build) does not close this over-read. They are different bugs.

## 3.7 What is still missing

The slide alone does not weaponize anything. Function and gadget offsets for 14.00
are still unavailable to us: carrying them over from 13.60 or from 14.22 is an
assumption that has to be checked per symbol at runtime. And a kernel
memory-corruption bug is still not in hand (see `06`).
