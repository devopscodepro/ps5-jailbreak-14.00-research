# 01 — Overview and Position

## Target

- Console: retail PlayStation 5, firmware **14.00**, development mode off, WebContent sandbox (`uid=1`, `is_in_sandbox=1`), not jailbroken.
- Entry point: the system web browser reached through the on-console user guide ("Руководство пользователя" / User's Guide), redirected to attacker-controlled content via a DNS rewrite of the manuals host on the local network. This is the standard PS5 userland entry surface.
- All testing was done on the author's own console over Remote Play.

## Threat model and what "black-box" means here

The attacker runs JavaScript inside the WebContent process. There is:

- **No kernel binary.** Firmware modules are encrypted; a 14.00 console cannot extract the key that decrypts its own firmware (that requires a jailbroken console on an older firmware). So there is no symbol table, no disassembly, no ground truth for kernel structures.
- **No readable native code at runtime.** PS5 enforces execute-only memory (XOM) on code pages (see `05-xom-barrier.md`). Even with an arbitrary read primitive, `.text` of the browser and of system libraries cannot be read — only executed. This is why exploit chains *compute* gadget addresses from leaks instead of scanning `.text`.

Everything below is therefore reverse-engineered from behavior (return codes, crashes, timing, leaked pointers), not from code.

## Position relative to the public scene (as of late 2026)

- The public Relapse chain covers firmware **7.00–13.60** and is closed by 14.00 (the `aio_multi_wait` kernel use-after-free is patched in 14.00).
- There is **no public kernel exploit** for 14.00/14.10 and **no public decrypted kernel dump** for those versions (the only public dump is 13.60, a live RAM reconstruction).
- Several private 14.x claims exist (various researchers), but none has shipped a public, verifiable payload.
- A parallel public 14.00 browser effort reports a userland R/W primitive but **no code leak** — it cannot locate the window it reads and writes.

This research independently reaches the userland R/W milestone and goes one step further: it **defeats ASLR** (module base is recovered) and **leaks a kernel pointer**. In other words, the addressing primitive missing from the parallel public effort is present here. The remaining gap — shared with the entire scene — is a kernel memory-corruption bug and 14.00 kernel offsets, which are gated behind the lack of a decrypted kernel.

## Summary of the stages

1. **Userland arbitrary read/write** in the browser — reliable. (`02`)
2. **ASLR defeat** — module base computed from a leaked pointer. (`02`)
3. **Native code execution** — an independent ROP chain that performs native syscalls, repeatable without reboot. (`02`)
4. **Kernel KASLR leak** — an offset-free info-leak that returns a kernel `.text` pointer and proves KASLR is enabled. (`03`)
5. **Surface mapping** — a worker-isolated probe that produced a full reachability map of PS5-custom syscalls from the sandbox. (`04`)
6. **Barrier characterization** — XOM confirmed, and the four structural blockers to a 14.00 kernel exploit enumerated. (`05`, `06`)
