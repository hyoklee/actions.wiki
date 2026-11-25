# netCDF-C + CLIO test matrix

The full netCDF-C test suite — unit tests, tool tests and the nc_perf
performance tests — run on three platforms against three HDF5 storage stacks:
stock HDF5, the clio-core HDF5 **VFD** (`HDF5_DRIVER=clio_vfd`), and the
clio-core HDF5 **VOL** connector (`HDF5_VOL_CONNECTOR=clio`).

Each row is rewritten by the platform's own workflow, so a platform that has not
run yet says so rather than borrowing another platform's numbers.

| platform | last run | baseline | clio_vfd | clio_vol | report |
| --- | --- | --- | --- | --- | --- |
| Linux (ubuntu-latest) | 2026-11-24 23:06 UTC · run [102](https://github.com/hyoklee/actions/actions/runs/45505032556) | :white_check_mark: 215/215 passed | :white_check_mark: 215/215 passed | :white_check_mark: 215/215 passed | [details](NetCDF-C-CLIO-Tests-Linux) | <!-- row:linux -->
| macOS (macos-latest) | 2026-11-25 00:16 UTC · run [107](https://github.com/hyoklee/actions/actions/runs/45512612997) | :white_check_mark: 215/215 passed | :white_check_mark: 215/215 passed | :white_check_mark: 215/215 passed | [details](NetCDF-C-CLIO-Tests-macOS) | <!-- row:macos -->
| Windows (windows-latest) | 2026-11-20 23:24 UTC · run [101](https://github.com/hyoklee/actions/actions/runs/44832856563) | :white_check_mark: 215/215 passed | :white_check_mark: 215/215 passed | :white_check_mark: 215/215 passed | [details](NetCDF-C-CLIO-Tests-Windows) | <!-- row:windows -->

Workflows: [`nc4-clio-test.yml`](https://github.com/hyoklee/actions/blob/main/.github/workflows/nc4-clio-test.yml),
[`nc4-clio-test-mac.yml`](https://github.com/hyoklee/actions/blob/main/.github/workflows/nc4-clio-test-mac.yml),
[`nc4-clio-test-win.yml`](https://github.com/hyoklee/actions/blob/main/.github/workflows/nc4-clio-test-win.yml).

## What each row means

All three variants of a platform run the **same** netCDF-C and HDF5 build; only
the HDF5 plugin environment differs. A test that passes on the baseline and
fails under a CLIO variant is therefore attributable to the adapter, and each
platform's report leads with exactly that list.

A cell can also say something other than a pass/fail count:

| cell | meaning |
| --- | --- |
| :no_entry_sign: adapter not built on this platform | the target does not exist or does not compile there — a platform gap, not a crash |
| :warning: never ran | `clio_run` would not become ready, so the variant was skipped |
| :hourglass: | the variant was killed at its wall-clock limit; the counts are partial |

There are no platform gaps left. Both adapters build on all three platforms as of
clio-core `dev` @ `d68f4f2b`: the VFD is gated on `CLIO_CTE_ENABLE_VFD` alone
(it used to be `if(UNIX AND ...)`, which is why earlier revisions of this page
said the Windows port was still on the `fs-descriptor-windows` branch), and the
`st_mtim` and `clock_gettime` problems that kept the VOL off macOS and Windows
are fixed. A run that still reports *adapter not built* is reporting a real
build failure, not a known gap.

## Root-cause pages

Every failure on the macOS and Windows rows has been reproduced locally and
traced to a specific defect, with patches:

* [Why the five macOS CLIO regressions time out — and the fixes](NetCDF-C-CLIO-Tests-macOS-Fixes)
* [Why every Windows failure happens — and the fixes](NetCDF-C-CLIO-Tests-Windows-Fixes)

Neither platform's failures were CLIO correctness bugs. The Windows page also
explains why the baseline row is not green — `nc_perf` does not compile with
MSVC, which costs 11 of the 204 tests in *every* variant.

## How the runs are triggered

Daily on a cron (Linux 13:00, macOS 15:00, Windows 17:00 UTC), but only when
`HDFGroup/hdf5@develop`, `Unidata/netcdf-c@main` or `iowarp/clio-core@dev` has
moved since the last run — the last tested triple is stamped into each platform
page as an HTML comment. Run any of them by hand from the Actions tab with
**force** to override the gate.

Setup, options and the failure modes worth knowing about are documented in
[`.github/scripts/NC4_CLIO_TEST.md`](https://github.com/hyoklee/actions/blob/main/.github/scripts/NC4_CLIO_TEST.md).
