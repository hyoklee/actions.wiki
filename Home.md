Welcome!

# FreeBSD 14.3 Flang

  You can't compile it. Disk space is not enough.

# NetBSD i386

[HDF5 on NetBSD i386](NetBSD-i386) — setup of the `i386_nbsd.yml` workflow
(cross-platform-actions v1.9.0, NetBSD 11.1, pkgsrc gcc12/gfortran, zlib and
szip), and the two Fortran failures it found: a `REAL(16)` failure from mixing
the base `cc` with pkgsrc gfortran, and a 32-bit bug in `h5dsget_label_f`.

# FAQ

* `container:` works only on Linux.
* Solaris prepare fails if you install the existing packages only.

# netCDF-C over CLIO

[netCDF-C + CLIO test matrix](NetCDF-C-CLIO-Tests) — the full netCDF-C suite
(unit, tool and nc_perf performance tests) on Linux/macOS/Windows against stock
HDF5, the clio-core HDF5 VFD, and the clio-core HDF5 VOL connector.

[Why the five macOS CLIO regressions time out — and the fixes](NetCDF-C-CLIO-Tests-macOS-Fixes)
— root cause of every macOS failure (a blocking runtime round trip per netCDF
operation that no result depends on), the three clio-core patches, and the
before/after numbers: all three variants go to 215/215.

[Why every Windows failure happens — and the fixes](NetCDF-C-CLIO-Tests-Windows-Fixes)
— root cause of all 35 Windows failures: `nc_perf` does not compile with MSVC
(11 tests lost in every variant, baseline included), and clio-core commits
544 MB of paging file per client process before writing a byte. Patches for
netCDF-C, clio-core and HDF5, and the one defect left open.
