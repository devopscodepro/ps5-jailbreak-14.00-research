# PS5 Firmware 14.00 — Jailbreak Research Notes

**Status (updated 2026-12-18): userland code execution + kernel KASLR leak achieved on 14.00; no kernel read/write.**

- The KASLR leak is now **independently reproduced** on 14.00 (five cold boots, raw bytes) and on 14.10 by another bench, and it turns out to disclose more than first described: the slice contains the address of `__stack_chk_guard`, which is a one-value anchor for the kernel slide. See [`docs/03`](docs/03-kernel-kaslr-leak.md).
- The two-thread same-id `aio_multi_delete` race does **not** produce a double-free. An earlier "double-free is live, blocked only at reclaim" claim is retracted, and the explanation of the lock has been corrected once more: validation runs under a shared lock, the free under an exclusive lock after a fresh lookup. See [`docs/07`](docs/07-aio-double-free-14.00.md).
- Public state of the scene on this date: the public ceiling is still **13.60**. Private 14.00–14.42 claims exist with an announced release date, but no code, offsets or independent verification.

This repository is a **documentation-only** write-up of independent research into
PlayStation 5 firmware **14.00**, carried out on the author's own console over
Remote Play. It contains **no exploit code, no payloads, and no working offset
tables** — only a description of what was achieved, the methodology, and the
findings, so that other researchers can compare notes and build on the results.

The goal of the research is a kernel exploit (the long-term aim being homebrew /
Linux on an owned console). The honest headline: from a black-box WebContent
sandbox position, **the full userland stage is solved and a live kernel KASLR
leak works, but a kernel memory-corruption bug has not been found, and reading
native code at runtime is blocked by the console's execute-only memory (XOM).**

---

## Why this is worth publishing

Public PS5 jailbreaks stop at firmware **13.60** (the Relapse chain, 7.00–13.60).
Firmware 14.00 patched the Relapse kernel bug and, as of this writing, has **no
public kernel exploit and no public decrypted kernel dump**. Independent 14.00
browser research (e.g. the `logicalpeyote777/ps5-14.00-jailbreak-research`
write-up) reports a userland read/write primitive but explicitly lists its
**WebKit base code leak as MISSING** — its chain "reads and writes a window it
cannot locate."

This research reaches the same userland milestone **and additionally defeats
ASLR and leaks a kernel pointer** — i.e. the addressing primitive that the
parallel public effort is missing. That is the specific increment offered here.

---

## What is DEMONSTRATED (on-device, firmware 14.00)

| Capability | State |
|---|---|
| Browser arbitrary read/write (heap) | ✅ reliable |
| ASLR defeat — module base computed from a leak | ✅ |
| End-to-end native code execution (ROP, native syscalls) on an independent chain | ✅ repeatable |
| Kernel KASLR info-leak (kernel stack slice: return addresses and the address of `__stack_chk_guard`) | ✅ characterized, offset-free, independently reproduced on 14.00 and 14.10 |
| Full reachability map of PS5-custom syscalls from the WebContent sandbox | ✅ |

## What is NOT achieved / what blocks it

| Item | State |
|---|---|
| Kernel memory-corruption bug yielding kernel R/W | ❌ not found. The two-thread same-id `aio_multi_delete` race yields a single free (validation under a shared lock, free under an exclusive lock after a fresh lookup; the loser finds nothing). Earlier "live, blocked at reclaim" claim **retracted**. Whether the bug class is still open on 14.00 is unverified — the "closed in 14.20" statement is a public report, not something we have read from an image. See [`docs/07`](docs/07-aio-double-free-14.00.md). |
| Reading native code (libkernel / WebKit `.text`) at runtime | ❌ blocked by **XOM** (execute-only) |
| Decrypted 14.00 kernel binary for static analysis | ❌ none public (encryption + console cannot extract its own key). Static work here uses the public 13.60 live-RAM reconstruction; 14.00 function offsets remain unknown |

---

## Contents

- [`docs/01-overview-and-position.md`](docs/01-overview-and-position.md) — scope, threat model, position vs. the public scene.
- [`docs/02-userland-rw-and-code-exec.md`](docs/02-userland-rw-and-code-exec.md) — the userland stage: arbitrary R/W, ASLR defeat, native code execution.
- [`docs/03-kernel-kaslr-leak.md`](docs/03-kernel-kaslr-leak.md) — the kernel KASLR info-leak, what the leaked stack slice contains, the `__stack_chk_guard` anchor, and independent confirmation.
- [`docs/04-syscall-surface-map.md`](docs/04-syscall-surface-map.md) — worker-isolated probing and the custom-syscall reachability map.
- [`docs/05-xom-barrier.md`](docs/05-xom-barrier.md) — the execute-only-memory barrier, measured two ways.
- [`docs/06-conclusions-and-barriers.md`](docs/06-conclusions-and-barriers.md) — the four structural barriers and what a 14.00 kernel exploit still needs.
- [`docs/07-aio-double-free-14.00.md`](docs/07-aio-double-free-14.00.md) — **correction/retraction**: why the two-thread same-id `aio_multi_delete` race does *not* materialize a double-free on 14.00 (false-positive success signal; two-phase delete path; two on-device confirmations).

---

## Scope, ethics, and what is deliberately omitted

- All work was performed on **hardware owned by the author**, driven over Remote Play. This is security research on an owned device.
- This repository is **documentation only**. It deliberately omits: exploit source, payloads, working gadget/offset tables, the author's private environment details, and any third party's proprietary material. The intent is to share *findings and methodology*, not a weaponized chain.
- Firmware images, keys, and decryption are **not** distributed here and are out of scope.
- Nothing here enables piracy. A kernel exploit is not achieved; even if it were, game execution additionally requires a separate hypervisor bypass that is out of scope.

## Contributing

Corrections, confirmations/refutations on other firmware, and pointers to
complementary public work are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
No exploit code, offsets, or firmware/keys, please; link your own repo instead.

## License

[MIT](LICENSE) © 2026 Aleksei Popov.
