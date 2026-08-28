Welcome!

# FreeBSD 14.3 Flang

  You can't compile it. Disk space is not enough.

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
