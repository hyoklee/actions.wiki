# HDF5 on NetBSD i386

Workflow: [`i386_nbsd.yml`](https://github.com/hyoklee/actions/blob/main/.github/workflows/i386_nbsd.yml).
It builds and tests [hyoklee/hdf5](https://github.com/hyoklee/hdf5) on 32-bit
NetBSD with Fortran, zlib and szip, and reports to
[my.cdash.org](https://my.cdash.org/index.php?project=HDF5) as site
`nbsd-11.1.i386`, build name `hk/f/sz/zl`.

## Setup

| Item | Value |
| --- | --- |
| VM | `cross-platform-actions/action@v1.9.0`, `operating_system: netbsd`, `architecture: i386`, `version: '11.1'` |
| Host | `ubuntu-latest` |
| Memory | 3G, 2 CPUs |
| C and Fortran | pkgsrc `gcc12` (12.5.0): `/usr/pkg/gcc12/bin/gcc` and `gfortran` |
| Filters | pkgsrc `zlib-1.3.1`, `libaec-1.1.3` |
| CMake | pkgsrc 4.4.3 |
| Run time | about 11 minutes |

* cross-platform-actions has NetBSD i386 images only for 11.0 and 11.1. They
  were added in v1.9.0 (2026-12-22); older action versions cannot run this.
* The NetBSD/i386 kernel has no PAE, so the action caps the VM at 3583M.
  Asking for 3G stays under that.
* `pkgin` has binary packages for everything used here on 11.1 i386.
* pkgsrc installs under `/usr/pkg`, so CMake needs
  `-DCMAKE_PREFIX_PATH=/usr/pkg` to find zlib and libaec.
* To test a branch of the fork, start the workflow manually and set its `ref`
  input. A push to `main` tests the fork's default branch.
* `ctest -D Experimental` does not print test output. The workflow runs the
  failed tests again with `--rerun-failed --output-on-failure`, so the reason
  is in the log.

## Results

| Options | hdf5 | Tests | Run |
| --- | --- | --- | --- |
| defaults | develop | 2876 / 2876 | [51663668839](https://github.com/hyoklee/actions/actions/runs/51663668839) |
| zlib, szip | develop | 3039 / 3039 | [51667825632](https://github.com/hyoklee/actions/actions/runs/51667825632) |
| Fortran, zlib, szip; C with base `cc` | develop | 3258 / 3260 | [51677663969](https://github.com/hyoklee/actions/actions/runs/51677663969) |
| Fortran, zlib, szip; C with pkgsrc gcc | develop | 3259 / 3260 | [51680238426](https://github.com/hyoklee/actions/actions/runs/51680238426) |
| Fortran, zlib, szip; C with pkgsrc gcc | PR 393 branch | 3260 / 3260 | [51680894373](https://github.com/hyoklee/actions/actions/runs/51680894373) |
| Fortran, zlib, szip; C with pkgsrc gcc | develop after PR 393 | 3260 / 3260 | [51690611990](https://github.com/hyoklee/actions/actions/runs/51690611990) |

The C library, tools, zlib and szip pass on i386 with no changes. Both
failures came with Fortran.

## Finding 1: `REAL(16)` fails when C and Fortran come from different gcc builds

`FORTRAN_testhdf5_fortran` failed:

```
 ERROR: INCORRECT REAL VALIDATION h5dfill_f
    Incorrect h5dfill value (R16).
    At index 2
 Filling dataspace elements                                                            *FAILED*
 Direct chunk IO                                                                       *FAILED*
```

NetBSD's base system has `cc` (gcc 12.5.0) but no Fortran compiler, so
gfortran has to come from the pkgsrc `gcc12` package. The first attempt used
the base `cc` for C and pkgsrc gfortran for Fortran. The configure log shows
the mismatch:

```
-- Looking for include file quadmath.h - not found
-- ....REAL KINDS FOUND {4,8,10,16}
-- ....FOUND SIZEOF for REAL KINDs {4,8,12,16}
```

The base `cc` has no `quadmath.h`, while gfortran offers `REAL(16)`. The C
library is then built without a 16-byte float type to match it.

**Fix (workflow only):** build C with the gcc from the same package,
`CC=/usr/pkg/gcc12/bin/gcc`. `quadmath.h` is then found and the test passes.
Also put `/usr/pkg/gcc12/lib` on `LD_LIBRARY_PATH`.

Not investigated: whether HDF5 should refuse `REAL(16)` at configure time when
the C compiler has no matching type, instead of building tests that fail.

## Finding 2: `h5dsget_label_f` returns a wrong length on 32-bit platforms

`H5_f90_ex_ds1` failed its output comparison. The example asks for a label
with `label_len = 25` and prints `label(1:label_len)`; it printed 25
characters where `X` was expected.

Cause, in `hl/fortran/src/H5DSff.F90`: the interface to the C function declared
a 64-bit return value,

```fortran
INTEGER(HSSIZE_T) FUNCTION H5DSget_label(did, idx, label, size) &
     BIND(C, NAME='H5DSget_label')
```

but the C function returns `ssize_t`, which is 32 bits on i386:

```c
H5HL_DLL ssize_t H5DSget_label(hid_t did, unsigned int idx, char *label, size_t size);
```

The upper half of the value Fortran reads is undefined. The length is wrong,
or looks negative, in which case the routine returns `errcode = -1` and leaves
`size` at 25. On 64-bit platforms both kinds are 8 bytes, which is why no
other platform showed it.

**Fix:** declare the return value as `INTEGER(SIZE_T)`, as the other Fortran
interfaces to `ssize_t` functions (`H5Eget_msg`, `H5Rget_obj_name`) already do.

* Issue: [hyoklee/hdf5#392](https://github.com/hyoklee/hdf5/issues/392)
* PR: [hyoklee/hdf5#393](https://github.com/hyoklee/hdf5/pull/393), merged to
  `develop` as `90a6f311a74`

Upstream has the same bug. It came in with
[HDFGroup/hdf5#6327](https://github.com/HDFGroup/hdf5/pull/6327) (merged
2026-03-30), which replaced the C wrapper `h5dsget_label_c` with a direct
`BIND(C)` call. Reported as
[HDFGroup/hdf5#7050](https://github.com/HDFGroup/hdf5/issues/7050) with the
fix as a suggestion; no PR was opened upstream.

## Notes

* CMake prints `Found libaec: ... missing components: shared`. The szip tests
  still run and pass. Not investigated.
* On PR 393, the fork's `win msmpi` check failed on `windows-2025-vs2026` in
  one parallel C test, `MPI_TEST_t_pmulti_dset`. The same test passed on
  `windows-2022` and `windows-2025` for the same commit. The cause was not
  investigated.
