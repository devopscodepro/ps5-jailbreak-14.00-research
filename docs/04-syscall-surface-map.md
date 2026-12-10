# 04 — Custom-Syscall Surface Map (Worker-Isolated Probing)

With native code execution available (`02`), the next question is: which
PS5-custom syscalls are reachable from the WebContent sandbox on 14.00, and which
return success? Those that both dispatch and operate on attacker arguments are the
memory-corruption hunting ground.

## 4.1 The worker-isolated probe (method)

Probing syscalls blindly is dangerous: a syscall that faults or blocks on the
hijacked main thread hangs the whole page, which forces a reload and degrades the
environment between attempts.

The probe solves this by running each tested syscall on a **fresh thread**
(`thr_new`): the worker sets up its own TLS self-pointer and stack, runs a
one-syscall ROP chain, writes the return value and a done-marker into shared
memory, and exits (`thr_exit`). The main thread polls the done-marker with a
timeout. A syscall that blocks or faults then stalls **only that worker thread** —
the main thread stays responsive, so the entire map can be collected in a single
page load without watchdog stalls.

Key insight: several syscalls that appeared to "hang" when called on the main
thread actually return cleanly (usually `-1`) on a worker. The hang was an
artifact of the libc wrapper's error path executing on the hijacked main thread,
**not** a kernel-level block. This matters for anyone mapping the surface: a
main-thread hang is not evidence that a syscall is unreachable.

## 4.2 Reachability map (firmware 14.00, WebContent sandbox)

**Functional — return success with trivial/zero arguments:**

| Syscall | Observed result |
|---|---|
| `getpid`, `getuid` | normal values (`uid=1`) |
| `is_in_sandbox` | `1` |
| `is_development_mode` | `0` (retail) |
| `get_authinfo` | success |
| `mdbg_service` | success |
| `namedobj_create` | returns a created object id |
| `blockpool_open` | returns an open fd |
| `dynlib_get_list` | success |
| `get_vm_map_timestamp` | returns a timestamp |

**Reachable but returns `-1` on zero arguments** (dispatch is reached; arguments
rejected — these take pointer/struct arguments whose layout is not public):

`get_sdk_compiled_version`, `get_proc_type_info`, `get_kernel_mem_statistics`,
`virtual_query`, `dynlib_get_info_ex`, `regmgr_call`, `test_debug_rwmem`,
`ipmimgr_call`, `batch_map`, `dmem_container`, `dynlib_get_info`,
`get_map_statistics`, `get_page_table_stats`, `get_resident_count`,
`get_paging_stats_threads`, `virtual_query_all`.

(Syscall numbers are deliberately omitted here; they are recoverable from public
syscall tables and are not the contribution of this document.)

## 4.3 The signature wall

The most promising memory-corruption leads were the functional dispatchers that
manage objects/memory — in particular the **blockpool** family (open succeeds, so
`map`/`batch`/`unmap`/`move` become reachable) and **namedobj**.

Empirically, `blockpool_open` succeeds, but `blockpool_map` / `blockpool_batch` /
`blockpool_unmap` / `blockpool_move` all return `-1` for every scalar-argument
guess tried. These syscalls almost certainly take a **pointer to an argument
struct**, not scalars, and the search space over argument order × values ×
struct layout is large with only a `-1`/success oracle.

Public prototypes for blockpool/namedobj are not available (the usual wiki
columns are blank). The one remaining runtime route to the signatures — reading
the libkernel wrapper code — is blocked by XOM (see `05`). Without a decrypted
kernel/library binary, the signatures cannot be recovered, so blind fuzzing of
these dispatchers is not tractable from this position.
