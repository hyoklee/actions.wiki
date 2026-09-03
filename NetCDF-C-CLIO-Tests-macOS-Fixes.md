# Why the five macOS CLIO regressions time out — and the fixes

Root-cause analysis for the five rows under "Tests that pass on the baseline but
fail under CLIO" on [NetCDF-C CLIO Tests — macOS](NetCDF-C-CLIO-Tests-macOS),
reproduced and fixed locally on an Intel Mac (macOS 12.7.6, 4 cores) against the
same three trees `.github/workflows/nc4-clio-test-mac.yml` builds.

A second round, at [Round two: the write side of the same defect](#round-two-the-write-side-of-the-same-defect),
covers two later rows -- `nc_perf_tst_attsperf` and `nc_perf_tst_files3` under
`clio_vfd`. Same defect class, opposite side of the tier: the write path pays a
blocking round trip per HDF5 write callback to populate a cache that reads never
consult unless `CLIO_VFD_READ_TIER` is set, which this harness never sets. Those
two were diagnosed from CI alone, not on a Mac, and the section is as much about
how nearly the run-to-run noise misled the diagnosis.

The fix -- one condition, merged as iowarp/clio-core#1075 -- clears both, at
the cost of a residual on the write-heavy test that is recorded rather than
papered over.

## In one sentence

Not one of the five is a hang or a wrong answer. Every one is the same
arithmetic: a test that issues tens of thousands of small netCDF operations,
multiplied by a per-operation **blocking round trip to the `clio_run` runtime
that cannot change the result** — and in each case the CLIO tier that round trip
serves cannot be used by that workload at all.

## Results

Per-test wall clock. "before" is clio-core `dev` as published; "after" is the
same tree with the three patches below. Every "before" figure is a kill at the
cap, not a completion — CI uses `ctest --timeout 1200`, and the local before-run
capped at 600 s once the shape was established.

| variant | test | stock HDF5 | before | after |
| --- | --- | ---: | ---: | ---: |
| `clio_vfd` | `nc_test4_tst_files4` | 21.9 s | killed at cap | **21 s** |
| `clio_vol` | `nc_test4_tst_files4` | 21.9 s | killed at cap | **24 s** |
| `clio_vol` | `nc_perf_tst_files3` | 24.5 s | killed at cap | **148 s** |
| `clio_vol` | `nc_perf_tst_bm_rando` | 73.2 s | killed at cap | **28 s** |
| `clio_vol` | `nc_test` | 13 s | killed at cap | **922 s** |

`nc_test` passes, but with only a 1.3× margin against the 1200 s limit, and that
margin is not another defect — it is the tier doing genuine work on a workload it
cannot help. Run with `CLIO_VOL_CACHE=0`, so the connector is a pure
pass-through, the same test takes about 25 s; the remaining ~900 s is one
`PutBlob` per whole-variable write and a `GetBlobSize` plus a `GetBlob` per whole
read, on datasets of a few elements each, across 136 variables. There is no size
floor below which the connector declines to stage, so a four-byte dataset costs a
round trip to save four bytes. Whether there should be one is an
admission-policy question for clio-core rather than something to patch from
here; it is recorded in the issue. (`CLIO_VOL_ADMIT=read-miss` is not an escape
— it was still running after 10 minutes when I stopped it.)

The clearest single number is a loop of read-only `H5Fopen`/`H5Fclose` on a
one-dataset file — the inner loop of `tst_files4`, isolated so the per-open cost
can be read directly instead of inferred:

| variant | per open/close cycle, before | after |
| --- | ---: | ---: |
| stock HDF5 (sec2 / native VOL) | 0.073 ms | 0.076 ms |
| `clio_vfd` | 18.370 ms | **0.129 ms** |
| `clio_vol` | 60.542 ms | **0.091 ms** |

At 60.5 ms a cycle, `tst_files4`'s 32768 cycles cost 1983 s on their own — which
is why the 1200 s per-test limit was never survivable, and why raising the limit
would have been the wrong answer.

And the whole suite, same build, one `clio_run` per variant, `ctest -j4
--timeout 1200` — the check that the fixes cost nothing elsewhere:

| variant | published macOS run | with the fixes | wall clock |
| --- | --- | --- | ---: |
| `baseline` | 215/215 passed | 215/215 passed | 156 s |
| `clio_vfd` | 1 failed of 215 | **215/215 passed** | 618 s |
| `clio_vol` | 4 failed of 215 | **215/215 passed** | 1106 s |

Nothing regressed, both CLIO variants now pass everything the stock stack does,
and `clio_vol`'s wall clock drops from 45m55s to 18m26s.

## The three defects

All three are in clio-core; netCDF-C and HDF5 needed no patches.

### 1. The VOL re-asks the runtime whether an empty tier is empty

`context-transfer-engine/adapter/hdf5_vol/clio_vol.cc`

`clio_dataset_write` sends every write that is not a whole-dataset, independent,
type-matching, non-collective transfer down the native branch and then calls
`clio_invalidate_dataset` — a blocking `AsyncDelBlob(...).Wait()` on
`<dataset>/chunk_0`. A selection read enters `clio_serve_selection`, whose first
act is `clio_cache_populated` — a blocking `AsyncGetBlobSize(...).Wait()` on the
same blob.

Every netCDF `nc_put_vara_*` **is** a hyperslab write, so every write takes the
invalidating branch, and after the first one the blob is already gone: each later
call is a round trip that deletes nothing and returns `DelBlob`'s "blob not
found". Every read then hit-tests the image those writes just destroyed and
misses. The tier is structurally unusable for a hyperslab workload — a partial
write invalidates the whole-dataset linear image the tier would have to serve
from — and the workload pays a round trip per transfer for it anyway.

`tst_files3` issues 7680 `nc_put_vara_float` per dump and dumps several times.
`bm_rando` writes 1000 records and then reads 10000 at random. `nc_test` drives
136 variables over five formats.

**Fix:** memoize the one fact the handle established. `image_known_absent` is set
by a successful invalidation or by a hit test that came back empty, and cleared
the instant a `chunk_0` put is submitted; while it holds, both RPCs are skipped.
It records what this process did rather than guessing about the tier — the first
look at a freshly opened dataset still asks the runtime. The whole-read hit test
now goes through `clio_cache_populated` too, so both read paths share one notion
of whether the tier holds an image.

### 2. The VOL resolves the CTE tag inside every `H5Fopen`

Same file, `clio_make_file`. Every open resolved the file's CTE tag and verified
its coherence stamp — `GetOrCreateTag`, then the stamp's `GetBlobSize` and
`GetBlob`, plus a `DelTag` and a second `GetOrCreateTag` when the stamp does not
match — and every close answered with a stamp `PutBlob`. Four to six blocking
round trips per open/close cycle.

Nothing needs any of it until something reaches for a blob, and netCDF-4's
`nc_open` never does: it reads groups, dimensions, variable definitions and
attribute values, and issues no `H5Dread`. `tst_files4` opens and closes one file
32768 times — roughly 130k round trips of bookkeeping for a tier the loop never
touches.

**Fix:** bind the tag in a new `clio_file_bind_tag`, called from
`clio_cache_usable` — the single door every tier access already goes through, so
no caller can reach a blob with an unbound tag and none can forget to bind one.
One attempt per open, with failure latched so it is not retried per transfer.
Two places then have to know a tag may not exist: `clio_invalidate_dataset`
returns early rather than binding one (binding there would put the whole cost
back on the first hyperslab write of every file), and `clio_file_close` skips the
coherence stamp — the stamp licenses a tag's contents, and there are none. If
such a file *was* modified, the stamp left by whichever open last wrote one no
longer matches it, so the next open drops the tag and fails closed: the same
answer, without a round trip per close. `CLIO_REQUIRE_RUNTIME` keeps the eager
bind, because its contract is that a file which cannot use the tier fails to
*open* rather than degrading quietly.

### 3. The VFD attaches a cache handle to read-only opens

`context-transfer-engine/adapter/vfd/H5FDclio.cc`, `H5FD__clio_open`

The driver opens a CTE cache handle whenever the FAPL asks for the tier, without
consulting `flags`. Such a handle can never be used on a read-only file:
`H5FD__clio_do_read` goes to the authoritative descriptor unconditionally (the
tier is, in the driver's own words, "populated on write, not yet served on
reads"), and `H5FD__clio_do_write` — the only writer — cannot run without
`H5F_ACC_RDWR`. The handle is opened, never touched, and closed.

That is two blocking client round trips per cycle (`OpenFd`'s `AsyncOpen`,
`CloseFd`'s `AsyncClose`), and the open one is serviced by `Runtime::Open`, which
for an open without `O_CREAT` awaits a `TagQuery` and then a `GetTagSize` inside
the runtime. `tst_files4`'s 32768 read-only cycles come to ~66k client round
trips for a tier no byte is ever read from.

**Fix:** turn the cache off for a read-only open, decided before the
`H5FD__clio_cache_available()` probe so such an open also skips the runtime
attach and its retry timeout. Every tier operation in the driver is already
guarded by `H5FD__clio_cache_live(file->fd)`, false when no handle was opened, so
nothing else changes. Writable opens are unaffected.

## Issues and pull requests

| defect | issue | pull request | status |
| --- | --- | --- | --- |
| VOL: a blocking round trip per hyperslab transfer | [iowarp/clio-core#1054](https://github.com/iowarp/clio-core/issues/1054) | [#1057](https://github.com/iowarp/clio-core/pull/1057) | **merged** 2026-08-29 |
| VOL: tag + coherence stamp resolved in every `H5Fopen` | [iowarp/clio-core#1055](https://github.com/iowarp/clio-core/issues/1055) | [#1057](https://github.com/iowarp/clio-core/pull/1057) | **merged** 2026-08-29 |
| VFD: cache handle attached to read-only opens | [iowarp/clio-core#1056](https://github.com/iowarp/clio-core/issues/1056) | [#1058](https://github.com/iowarp/clio-core/pull/1058) | **merged** 2026-09-02 |
| VFD: every write populates a tier reads never consult | [iowarp/clio-core#1074](https://github.com/iowarp/clio-core/issues/1074) | [#1075](https://github.com/iowarp/clio-core/pull/1075) | **merged to fork dev** 2026-09-03 |

### Where that leaves the matrix

Run #14 (2026-08-31) shows the merge taking effect and the gap that remains:

| variant | run #10 (before) | run #14 (with #1057) | with #1058 applied locally |
| --- | --- | --- | --- |
| `baseline` | 215/215 · 1m19s | 215/215 · 1m09s | 215/215 |
| `clio_vfd` | 1 failed · 28m31s | 1 failed · 25m01s | **215/215 · 616 s** |
| `clio_vol` | 4 failed · 45m55s | **215/215 · 18m03s** | — |

The one test still failing, `nc_test4_tst_files4` under `clio_vfd`, is exactly
what [#1058](https://github.com/iowarp/clio-core/pull/1058) fixes. Re-verified
on 2026-08-31 against the precise commits run #14 tested — HDF5 `904ef116924`,
netCDF-C `61e3662f5`, clio-core `523004c9`:

| `nc_test4_tst_files4` | result |
| --- | ---: |
| baseline | 20 s, passes |
| `clio_vfd`, `dev` as-is | killed at 1200 s |
| `clio_vfd`, `dev` + #1058 | **20 s, passes** |

The patch needed no changes to apply to the newer `dev`. Note that the HDF5
commit in that run carries `Do not push an error when a driver has no info
block`, which changes `H5Pget_driver_info` — called directly in
`H5FD__clio_open` — and it makes no difference here either way: the timeout is
the cache-handle attach, not the FAPL lookup.

Branches on the fork:
[`fix/clio-vol-runtime-round-trips`](https://github.com/hyoklee/core/tree/fix/clio-vol-runtime-round-trips)
and
[`fix/clio-vfd-readonly-cache-handle`](https://github.com/hyoklee/core/tree/fix/clio-vfd-readonly-cache-handle).

HDF5 needed no patches. netCDF-C needed none for these five failures either, but
one unrelated defect turned up while running the suite and has been sent
upstream:

| defect | issue | pull request |
| --- | --- | --- |
| `nc_perf`: CMake does not order the shell tests after `tst_create_files` | [Unidata/netcdf-c#3443](https://github.com/Unidata/netcdf-c/issues/3443) | [#3444](https://github.com/Unidata/netcdf-c/pull/3444) |

That is the bug `apply_nc_perf_test_order` in `.github/scripts/nc4_clio_test.sh`
has been working around. `Makefile.am` declares the four orderings explicitly
(`run_bm_test1.log: tst_create_files.log` and friends); `nc_perf/CMakeLists.txt`
declares none, so `ctest -j` starts the readers alongside the writer. On a build
tree without the files already present, `run_bm_elena` and `run_bm_test2` fail
outright; with them present — the usual state of a developer's tree or a CI
cache — the readers silently read torn data instead, because `bm_file` returns
the netCDF error without printing anything. If [#3444](https://github.com/Unidata/netcdf-c/pull/3444)
lands, the driver's workaround becomes a self-announcing no-op and can be
dropped.

## Reproducing on a developer Mac

The workflow gets clio-core's dependency set from the conda env
`CI/ci-deps.sh` builds. On a machine without that env, three things have to be
pointed somewhere else — none of them a clio-core defect, all of them easy to
trip over:

* **`<coroutine>`.** `context-runtime/include/clio_runtime/task.h` needs it and
  Apple clang 14 — the newest Xcode macOS 12 accepts — does not have it. Build
  with Homebrew LLVM (`CC=/usr/local/opt/llvm/bin/clang`,
  `CXX=/usr/local/opt/llvm/bin/clang++`). HDF5 and netCDF-C are C, so no process
  ends up with two libc++ images.
* **libc++ header order.** Homebrew's libc++ 22 refuses to build when a
  `-isystem` directory shadows its own `stddef.h`. CMake adds one whenever a
  dependency resolves into the macOS SDK, so point zlib, curl and expat at
  Homebrew (`-DZLIB_INCLUDE_DIR=/usr/local/opt/zlib/include`,
  `-DCURL_INCLUDE_DIR=/usr/local/opt/curl/include`,
  `-DEXPAT_INCLUDE_DIR=/usr/local/opt/expat/include`, plus the matching
  `_LIBRARY` variables).
* **An unrelated active conda env.** Its `lib` reaches the link line through
  pkg-config, and a 2021-vintage `libc++.dylib` there loses the iostream
  vtables. Build outside it.

With that in place the workflow's own driver does the rest:

```
bash .github/scripts/nc4_clio_test.sh \
  --hdf5-src ~/hdf5 --netcdf-src ~/netcdf-c --clio-src ~/clio-core \
  --work-dir ~/nc4-clio-work --results-dir ~/nc4-clio-results
```

Two more caveats, and the second one cost an hour:

* The driver only appends its `nc_perf` test-order patch to a checkout it cloned
  itself, so `nc_perf_run_bm_test1`/`test2`/`elena` can race
  `nc_perf_tst_create_files` under `ctest -j`. Append the `DEPENDS` block from
  `apply_nc_perf_test_order` in the driver by hand, or take
  [Unidata/netcdf-c#3444](https://github.com/Unidata/netcdf-c/pull/3444) — the
  failures it causes otherwise look like CLIO regressions.
* **Do not put a conda prefix on `CMAKE_PREFIX_PATH` for the netCDF-C
  configure.** netCDF-C finds blosc and bz2 in `$CONDA_PREFIX/include` and adds
  that whole directory to its *global* `-I` list, ahead of HDF5's own `-isystem`
  entry. If the same directory holds an `hdf5.h` — a conda base env very likely
  does — then every test that includes `<hdf5.h>` directly compiles against
  *that* version and links the one under test. All of `h5_test`, plus
  `nc_test4_tst_h_transient_types`, `tst_interops_dims` and
  `tst_virtual_datasets`, then abort inside `H5check_version` with
  `Headers are 1.12.1, library is 2.3.0`. That is 19 baseline failures, none of
  them real, and they look exactly like a broken build of HDF5. Configure with
  `-DCMAKE_PREFIX_PATH=<hdf5-install>` and `-DENABLE_BLOSC=OFF -DENABLE_BZ2=OFF`.

The second one is worth flagging for the workflow itself: `nc4-clio-test-mac.yml`
exports `CMAKE_PREFIX_PATH="${CONDA_PREFIX}:..."` before calling the driver,
because clio-core's dependencies live in that env — and the driver's ABI gate
(`check_links_our_hdf5`) verifies that the clio *plugins* resolve the HDF5 under
test, but nothing checks that netCDF-C's own tests **compiled** against the HDF5
they link. The published macOS baseline is 215/215, so the `iowarp` env evidently
does not ship a competing `hdf5.h` today; if it ever does, the failure will
present as a large block of aborting baseline tests rather than as a
configuration problem.

## Round two: the write side of the same defect

Runs 15 through 18 put two new rows under `clio_vfd`, both timeouts at the
1200 s cap: `nc_perf_tst_attsperf` and `nc_perf_tst_files3`. They are the same
*kind* of defect as the three above — a per-operation blocking round trip — but
on the write path, and the diagnosis took a detour worth recording.

### The trap: three runs that disagree with each other

| test (`clio_vfd`) | run 15 | run 16 | run 17 | run 18 | baseline |
| --- | ---: | ---: | ---: | ---: | ---: |
| `nc_perf_tst_files3` | 781.7 | 1187.2 | **1200 ✗** | **1200 ✗** | 32.9 |
| `nc_perf_tst_attsperf` | 461.9 | 1123.6 | **1200 ✗** | 1053 ✓ | 38.0 |
| `nctest` | 31.7 | — | 119.8 | 31.8 | 0.3 |
| `nc_test4_tst_dims` | 69.4 | 10.9 | 10.3 | 102.9 | 0.07 |

Whole-variant totals move the same way: sum of test seconds 4432 → 6820 → 7979
→ 8243 for `clio_vfd`, while `clio_vol` sits flat at 3337/3655/3522/3484 and the
baseline creeps 312 → 410.

None of that drift is attributable to code. Between those runs clio-core changed
by two CI-only commits, HDF5 by a Dependabot Actions bump, and netCDF-C by
Windows-only work; the runner image was byte-identical (`macos-26-arm64`
20260728.0273.1) and the driver script had not been touched since before run 15.
`nc_test4_tst_dims` swinging 10 s → 103 s between runs 17 and 18 is the clearest
tell: **single-run comparisons on this variant are worthless.**

It would have been easy — and wrong — to read run 17 as a regression introduced
by whatever landed most recently.

### What actually costs the time

The macOS job had no `--ctest-include`, though the Windows job grew one on
`6a6c2b65` for exactly this purpose, so a single test's cost could not be read
out of a 215-test `-j4` total. Adding it, and then a `--vfd-config` knob to
separate the driver's own write-through from the CTE tier populate layered on
top, gives the whole answer in two rows:

| test | baseline | `clio_vfd` `cache=0` | `clio_vfd` `cache=1` |
| --- | ---: | ---: | ---: |
| `nc_perf_tst_files3` | 13.8 s | **12.9 s** | **223.0 s** |
| `nc_perf_tst_attsperf` | 10.8 s | **10.8 s** | **705.4 s** |

With the tier off the driver is at baseline parity. Every bit of the 16× and 65×
is the tier — and `tst_files3` takes 223 s standalone, not 1200. It only fails
because `-j4` inflates it past the cap: baseline inflates 2.4× from standalone to
full suite, `clio_vfd` more than 5.4×, since all four test processes serialise
through the one `clio_run`. That contention is the whole explanation for the
run-to-run instability above, and for why `tst_attsperf` — the *worse* test per
operation, at 65× — is the one that passed in run 18.

### The asymmetry

`H5FD__clio_do_write` write-throughs to the native file, then populates the tier:

```cpp
if (H5FD__clio_cache_live(file->fd)) {
  if (CLIO_CFS_CLIENT->PwriteFd(file->fd, buf, size, (off_t)addr) < 0) {
```

One blocking IPC round trip per HDF5 write callback, unbatched, no size floor.
HDF5 metadata writes are frequently a few bytes.

The two sides of the tier are not gated alike:

* the **read** path checks `H5FD__clio_read_tier_on()` — opt-in, and off unless
  `CLIO_VFD_READ_TIER` is set;
* the **write** populate checks only `H5FD__clio_cache_live(file->fd)`.

This harness never sets `CLIO_VFD_READ_TIER`. So every run of this suite pays a
round trip per write to fill a cache no read in the process will ever consult.

That also explains why [#1058](https://github.com/iowarp/clio-core/pull/1058)
did nothing for these two while moving the read-heavy tests sharply
(`nctest` 119.8 s → 31.8 s): #1058 stops the handle attaching on *read-only*
opens, and these are writers.

Reported as [iowarp/clio-core#1074](https://github.com/iowarp/clio-core/issues/1074),
then patched: [iowarp/clio-core#1075](https://github.com/iowarp/clio-core/pull/1075)
gates the write populate on the same read gate as every other tier call site --
one condition, `&& H5FD__clio_read_tier_on()`. Verified two ways before it was
merged. clio-core's own `ci-vfd` suite passes 4/4 on the branch, including the
`H5Fdelete` test that asserts the CTE tag exists after a write -- that tag comes
from `OpenFd`, independent of the populate this patch removes, so nothing about
tier bookkeeping broke. And the full netCDF-C CLIO suite, the one that found
this, run at `-j4` against the patched branch:

| variant | before | patched |
| --- | --- | --- |
| `baseline` | 215/215 · 423s | 215/215 · 423s |
| `clio_vfd` | 213/215 (2 timeouts) · ~8000s | **215/215 · 1431s** |
| `clio_vol` | 215/215 | 215/215 · 3507s |

Isolated (`ctest -j1`, one test at a time), the two individual numbers tell a
more honest story than the pass/fail line does:

| test | native baseline | before (`cache=1`) | patched | tier fully off (`cache=0`) |
| --- | ---: | ---: | ---: | ---: |
| `nc_perf_tst_attsperf` | 13.9 s | 705.4 s | **36.6 s** | 10.8 s |
| `nc_perf_tst_files3` | 15.4 s | 223.0 s | **181.7 s** | 12.9 s |

`attsperf` recovers almost fully -- 19×. `files3` only 1.2×, and the `cache=0`
column shows there is still room: something on that test's path costs the tier
beyond the write populate, most likely `OpenFd`/`CloseFd`/`FtruncateFd` across
its ~600 create/write/close cycles, none of which this patch touches and none
of which can be gated the same way -- clio-core's own test 14 depends on
`OpenFd` creating the tag unconditionally. Left as further work rather than
folded into this patch or claimed as solved; the suite passes today because
181.7 s standalone still clears the 1200 s cap even under `-j4` contention, not
because the residual cost is gone.

Merged to `hyoklee/core:dev` as
[`4b85a2bf`](https://github.com/hyoklee/core/commit/4b85a2bff30a066bd52f0672820455e8d0fb3e9c),
which is the ref this suite's `clio_ref` default resolves to, so the next
scheduled run picks it up with no workflow change. Not yet merged upstream at
[iowarp/clio-core#1075](https://github.com/iowarp/clio-core/pull/1075).

### Harness changes this needed

Three, all in `hyoklee/actions`, all defaulting to today's behaviour, and all
non-publishing so a filtered or reconfigured run cannot overwrite the wiki with
totals that are not comparable:

| commit | what |
| --- | --- |
| [`1cb1ff49`](https://github.com/hyoklee/actions/commit/1cb1ff49) | `ctest_include` on the macOS job, matching the Windows one |
| [`3ce04960`](https://github.com/hyoklee/actions/commit/3ce04960) | `--vfd-config` / `vfd_config`, to set `HDF5_DRIVER_CONFIG` for `clio_vfd` |
| [`47dbd773`](https://github.com/hyoklee/actions/commit/47dbd773) | `clio_ref`, to test a candidate clio-core branch before it merges |

## What was *not* wrong

Worth recording, because each was a plausible first guess:

* **Not a deadlock.** Every failing test was making forward progress the whole
  time; the CI logs end after `ClientInit` only because the tests print nothing
  during their inner loops.
* **Not a correctness bug.** All five now run to completion and report success —
  `nc_test` ends on `*** Total number of failures: 0`.
* **Not a netCDF-C or HDF5 defect.** `tst_files4`'s 32768-iteration open/close
  loop is a legitimate stress test of HDF5 file-identifier handling, and it is
  the adapters' job to be fast enough for it.
* **Not something a bigger `--test-timeout` would fix.** At the measured
  per-open cost the VOL needed ~1983 s for `tst_files4` alone, and the cost
  scales with the workload, not the clock.
