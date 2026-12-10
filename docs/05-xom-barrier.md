# 05 — The Execute-Only Memory (XOM) Barrier

A central finding, and the reason the signature-recovery route in `04` is closed:
**native code pages are execute-only on PS5 14.00**. They can be executed but not
read. This was measured directly, twice, including once on a freshly cold-booted
console to rule out memory-degradation artifacts.

## 5.1 Why it matters

If native code could be read at runtime, the libkernel syscall wrappers could be
disassembled to recover the argument marshalling (and thus the blockpool/namedobj
signatures from `04`). XOM forecloses that. It is also why working exploit chains
*compute* gadget addresses from a leaked base rather than scanning `.text` — a
detail consistent with XOM that is now confirmed by direct measurement rather than
assumed.

## 5.2 Measurement

The arbitrary read primitive from `02` was pointed at three classes of address,
with a control:

- **Control — JS heap buffer (our own ArrayBuffer):** read succeeds; the value
  returned by the type-confusion read matches an independent read of the same
  bytes exactly. The primitive is healthy.
- **Native `.text` (the browser module's code):** reading faults — the WebContent
  process crashes.
- **Native library data (libkernel):** reading also faults.

The failure is **deterministic at the heap/native boundary**: the heap read
succeeds and the first native read crashes, in the same run.

## 5.3 Cold-boot confirmation (ruling out environment degradation)

Because a long series of exploit retries can degrade the process's memory and
produce spurious out-of-memory behavior, the test was repeated on a **freshly
cold-booted console, as the first run after boot**:

- the full exploit chain was healthy (capture/pivot markers all good);
- the heap control read matched its independent reference exactly;
- the first native `.text` read crashed, and the on-screen dialog was
  **"insufficient system memory"** (the WebContent process dying from the read
  fault), **not** a script-timeout / watchdog dialog.

Because this reproduced on the first run after a cold boot, it is **not** an
artifact of a degraded environment. The conclusion holds: native code is
execute-only; the arbitrary-read primitive cannot read it.

## 5.4 Consequence

The runtime route to syscall signatures (and to any static kernel reasoning done
on-device) is closed. Recovering code requires a **decrypted binary obtained
off-device**, which brings back the firmware-encryption / no-public-dump problem
described in `06`.
