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
5. Read a 64-bit value at a fixed offset inside that region.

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
- This leak **provides that slide**. Combined with a known return-site offset
  (which a decrypted kernel would supply), it localizes the kernel.

## 3.3 Why this matters for the overall chain

A kernel write/corruption primitive, when one is found, needs a target address in
the (randomized) kernel. The public scene's chains that assume a kernel bug still
need a KASLR leak to aim it. This leak is that missing piece, demonstrated live on
14.00. It is one half of the two things a kernel exploit needs:

- ✅ **Where** (this leak — addressing the kernel), and
- ❌ **What** (a memory-corruption bug — not found; see `06`).
