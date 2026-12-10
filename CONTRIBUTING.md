# Contributing

This is a **documentation-only** research repository about PlayStation 5 firmware
14.00. The aim is to share findings and methodology so the community can compare
notes and build on the solved parts. Contributions that improve the accuracy and
usefulness of the notes are very welcome.

## What belongs here

- **Corrections** to the technical claims (a measurement that disagrees, a step
  that is wrong or imprecise).
- **Confirmations or refutations** on other hardware / firmware revisions — e.g.
  "the KASLR leak also works on 14.10", or "this syscall behaves differently".
- **Pointers** to complementary public work (other 14.00 browser chains, kernel
  dumps, offset tables) so the missing halves can be matched up.
- **Methodology improvements** described in prose.

## What does NOT belong here

To keep this repository a clean research artifact and nothing more, please do
**not** submit:

- Exploit source, payloads, or ready-to-run chains.
- Working gadget/offset tables or anything that amounts to a weaponized primitive.
- Firmware images, keys, or decryption material.
- Anyone's private data (console identifiers, IPs, accounts, local paths) or any
  third party's proprietary material.

If you have a working exploit, this is not the place to drop it — link to your own
repository instead and we can reference it.

## How to contribute

- **Open an issue** for a correction, a confirmation/refutation, or a pointer. Use
  the "Research finding / correction" template.
- **Open a pull request** for prose edits to the docs. Keep claims clearly labeled
  as *demonstrated*, *claimed/unverified*, or *theoretical* — this distinction is
  the point of the repository.

## Tone

Please keep the same honest framing as the existing notes: say what was actually
observed on-device, separate it from what is inferred, and don't overstate.
Negative results (things that *don't* work) are valuable here and are welcome.

## Scope reminder

Nothing here is intended to enable piracy. A kernel exploit is not achieved; the
repository documents a userland stage and a kernel information leak, plus the
barriers that stop the chain short of kernel read/write.
