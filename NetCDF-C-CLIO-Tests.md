# netCDF-C + CLIO test matrix

The full netCDF-C test suite — unit tests, tool tests and the nc_perf
performance tests — run on three platforms against three HDF5 storage stacks:
stock HDF5, the clio-core HDF5 **VFD** (`HDF5_DRIVER=clio_vfd`), and the
clio-core HDF5 **VOL** connector (`HDF5_VOL_CONNECTOR=clio`).

Each row is rewritten by the platform's own workflow, so a platform that has not
run yet says so rather than borrowing another platform's numbers.

| platform | last run | baseline | clio_vfd | clio_vol | report |
| --- | --- | --- | --- | --- | --- |
| Linux (ubuntu-latest) | 2026-08-26 16:05 UTC · run [11](https://github.com/hyoklee/actions/actions/runs/32986133590) | :white_check_mark: 215/215 passed | :white_check_mark: 215/215 passed | :white_check_mark: 215/215 passed | [details](NetCDF-C-CLIO-Tests-Linux) | <!-- row:linux -->
| macOS (macos-latest) | 2026-08-26 17:57 UTC · run [9](https://github.com/hyoklee/actions/actions/runs/32987542076) | :white_check_mark: 215/215 passed | :x: 1 failed of 215 | :x: 5 failed of 212 :hourglass: | [details](NetCDF-C-CLIO-Tests-macOS) | <!-- row:macos -->
| Windows (windows-latest) | 2026-08-25 18:11 UTC · run [8](https://github.com/hyoklee/actions/actions/runs/32877888416) | :x: 4 failed of 204 | :no_entry_sign: adapter not built on this platform | :x: 52 failed of 204 | [details](NetCDF-C-CLIO-Tests-Windows) | <!-- row:windows -->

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

Known platform gaps as of clio-core `dev` @ `a19a0356`: the HDF5 **VFD** target
is gated on `if(UNIX AND ...)` and so does not exist on Windows (the port,
[PR #950](https://github.com/iowarp/clio-core/pull/950), is on the
`fs-descriptor-windows` branch), and the **VOL** does not compile on macOS or
Windows — it reads `st.st_mtim`, which Darwin spells `st_mtimespec` and MSVC does
not have at all ([PR #971](https://github.com/iowarp/clio-core/pull/971)). Both
are reported as *adapter not built* rather than as an empty result.

## How the runs are triggered

Daily on a cron (Linux 13:00, macOS 15:00, Windows 17:00 UTC), but only when
`HDFGroup/hdf5@develop`, `Unidata/netcdf-c@main` or `iowarp/clio-core@dev` has
moved since the last run — the last tested triple is stamped into each platform
page as an HTML comment. Run any of them by hand from the Actions tab with
**force** to override the gate.

Setup, options and the failure modes worth knowing about are documented in
[`.github/scripts/NC4_CLIO_TEST.md`](https://github.com/hyoklee/actions/blob/main/.github/scripts/NC4_CLIO_TEST.md).
