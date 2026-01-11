`brew` and `port` installation paths are different.
`clang` + `gfortran` doesn't work. Linker will fail with `-fPIC` message even if you specify it.
`mpich-clang` port installs gcc/gfortran and builds `mpich` with it.
