# Terminus backend (draft, opt-in, untested in misaka)

## Why

misakaReborn's only KRW chain is DarkSword (`CVE-2025-43520`,
`misaka/Exploit/krw/exploit.m`); the alpha release targets
iOS 18 ~ 18.7.1. It has no iPhone 17 Pro / 17 Pro Max
(`iPhone18,1` / `iPhone18,2`) or iOS 27.0.1 (`24A446`) support:
the A18 special case keys on `iPhone17,`, `get_ios_major_version()`
maps build 24 to the iOS 26 `so_count` offset, and the kernel-slide
math hardcodes a different static base.

[Terminus](https://github.com/Revealer-team/Terminus) already has
runtime-validated KRW profiles for exactly those targets:

| Machine | Build | Status in Terminus |
| --- | --- | --- |
| `iPhone18,1` (17 Pro) | `24A446` (27.0.1) | KRW proof, bulk probe and SpringBoard RemoteCall overlay pass |
| `iPhone18,2` (17 Pro Max) | `24A446` (27.0.1) | KRW proof, bulk probe and kernel I/O conformance pass; kernelcache byte-identical to `iPhone18,1/24A446` (SHA-256 `349c4692…57e3`) |

misaka's architecture makes this a backend swap, not a rewrite:
`kfs.m` only uses the public `exploit_*` API in `exploit.h`.

## What this change does

- Adds `terminus_backend.{h,m}`: an adapter implementing the
  `exploit_*` read/write surface on Terminus `krw_init` /
  `krw_kreadbuf` / `krw_kwritebuf` / `krw_info`, gated to the exact
  machine + build above (`uname` + `kern.osversion`).
- `exploit_run()` dispatches exact Terminus targets to the adapter
  and never falls through to DarkSword on them (wrong offsets).
  All other devices keep the existing DarkSword path unchanged.
- Proc/task discovery (which DarkSword gets from its socket PCB
  chain) walks `allproc` (static `0xfffffe000b79c840` + slide, from
  the exact 24A446 kernelcache) and fails closed to `proc=0`.
  `exploit_get_pcbinfo()` / `exploit_get_rw_socket_pcb()` return 0
  on this backend; there is no socket carrier.
- **Default build is a stub**: `MISAKA_TERMINUS_BACKEND` is off, so
  no Terminus code is compiled and behavior only changes in that
  exact targets now fail with an explanatory log instead of running
  DarkSword with iOS 26 offsets.

## License decision needed (why sources are not vendored)

Terminus is GPL-3.0 (with exceptions only for Dopamine-derived
forks); misakaReborn is MIT. Vendoring or linking Terminus would
make the combined app subject to GPL-3.0. That is a maintainer
decision, so this draft ships only the adapter + gating + profile
constants, no Terminus code.

To enable after that decision: add Terminus `sources/krw/*`,
`sources/kaslr/*`, its `third_party` dependencies and the
`resources/*.hwx` carrier templates to the target (templates must
be bundle resources), add `sources/krw` to header search paths,
and build with `MISAKA_TERMINUS_BACKEND=1`.

## Unverified / known gaps

- **Untested**: this adapter has not been built with Xcode or run
  on device. Terminus KRW itself is validated on both targets;
  the misaka integration is not.
- `kfs.m` offsets are iOS 18.4-derived (vnode/namecache/proc).
  They are **not verified on 27.0.1**; file overwrite may need
  offset updates even with KRW working. The adapter reuses the
  same proc assumptions as `kfs.m` and validates pointers/PID.
- Terminus reads/writes go through ANE carriers and are far slower
  than DarkSword socket KRW (proof runs take ~2 minutes). `kfs`
  walks may need the bulk-read session
  (`krw_kread_bulk_session_begin/end`) for acceptable speed.
- No root, persistence, SPTM bypass or sandbox escape is claimed:
  this is kernel R/W only, same as the DarkSword backend's role.
  RemoteCall cleanup in Terminus is boot-scoped (reboot between
  attempts).
