# Why every Windows failure happens — and the fixes

Root-cause analysis for all 35 failures on
[NetCDF-C CLIO Tests — Windows](NetCDF-C-CLIO-Tests-Windows) (4 baseline plus 7
*Not Run*, 12 `clio_vfd`, 19 `clio_vol`), reproduced and fixed locally on
Windows 11 with MSVC 19.x (Visual Studio 18) against the same three trees
`.github/workflows/nc4-clio-test-win.yml` builds.

## In one sentence

Two defects account for 34 of the 35 rows, and neither is a CLIO correctness
bug: netCDF-C's `nc_perf` directory does not compile with MSVC, which costs 11
tests in *every* variant including the baseline; and clio-core backs its Windows
shared memory with the paging file in fully-committed sections, so every CLIO
client process charges 544 MB against the machine's commit limit before touching
a byte — and once that limit is reached, HDF5, ZeroMQ, the tests' own `malloc`s
and even Git-Bash's `fork` start failing in ways that name anything but the
cause. The 35th is a separate, pre-existing ZeroMQ abort in the CLIO client that is
still open.

## Results

Local run of the full suite, `ctest -j4 --timeout 1200`, a freshly started
`clio_run` per variant, the same netCDF-C and HDF5 build for all three.

| variant | published run #10 | with the fixes | wall clock |
| --- | --- | --- | ---: |
| `baseline` | 4 failed, 7 not run, of 204 | **204/204 passed** | 3m14s |
| `clio_vfd` | 12 failed of 204 | **203/204 passed** | 3m50s |
| `clio_vol` | 19 failed of 204 | **203/204 passed** | 5m23s |

The one remaining failure is the same test in both CLIO variants,
`ncdump_tst_nccopy5`, and it is [defect 4](#4-two-zeromq-failures-one-of-them-still-open)
below — present with and without any of these patches, and the only one of the 35
still without a root cause.

And the measurement that identifies the second defect, taken on a 32 GB host
(commit limit 37 234 MB) by creating eight 544 MB segments each way and writing
nothing to any of them:

| backing | commit charge | per segment |
| --- | ---: | ---: |
| `CreateFileMapping(INVALID_HANDLE_VALUE, …)` — clio-core today | **+4361 MB** | 545 MB |
| sparse file, `CreateFileMapping(hFile, …)` — with the fix | **0 MB** | 0 MB |

With the fix in place a running `clio_run` holds 3 675 MB of segments in
`%TEMP%\clio_<user>\` — `chi_main_segment` and `chi_metadata_segment` at 1 GiB
each, two 513 MB RAM bdevs, four 32 MB IPC rings, a 472 MB queue segment — and
`fsutil file queryvaliddata` reports **0 bytes of valid data** in every one of
them. Before the fix that same startup charged all 3 675 MB against the commit
limit. A `windows-latest` runner has 16 GB of RAM; the runtime alone was taking
roughly a quarter of the machine before a single test ran, and each of the four
concurrent test processes then asked for another 544 MB.

## The defects

### 1. `nc_perf` does not compile with MSVC — 11 failures in every variant

The published Windows report carries a banner that has been there since the
workflow was written:

> :warning: partial netCDF-C build: some test/tool targets did not compile.

That is 19 of the 23 sources in `nc_perf/`, from four independent causes:

* **`<sys/time.h>` and `<unistd.h>` included unguarded** in 18 files (`C1083`).
  All they need is `struct timeval` and `gettimeofday()`.
* **`bigmeta.c` uses GNU `getopt_long_only()` and `struct option`** (`C2079`,
  `C2078`, `C2065`). `<getopt.h>` is behind `HAVE_GETOPT_H`; the two uses are not.
* **`getopt`, `optarg`, `optind` unresolved** in `bm_file.c` and `tst_ar4*.c`
  (`LNK2019`). They reached getopt through `<unistd.h>`. netCDF-C already bundles
  `XGetopt` for exactly this and `USE_X_GETOPT` defaults ON under MSVC, but
  `nc_perf/CMakeLists.txt` never adds `${XGETOPTSRC}` the way `ncdump/` and
  `ncgen/` do.
* **`strtok_r` and `sbrk` unresolved** (`LNK2019`). MSVC spells the first
  `strtok_s`; the second has no Windows equivalent and its reading is only printed.

Five binaries are therefore missing, so `ctest` reports seven `nc_perf` tests as
*Not Run* and four shell tests as failed — **the same 11 rows in all three
variants**, which is why the baseline was never green and why 4 of the "CLIO"
failures were nothing of the kind.

**Fix:** one new `nc_perf/nc_perf_compat.h` supplying `struct timeval`,
`gettimeofday()`, `struct rusage`, `getrusage()` and `strtok_r` on Windows and
pulling in the bundled `XGetopt` there; the 19 sources include it in place of the
raw POSIX headers. `${XGETOPTSRC}` goes on the four targets that call `getopt`. A
`HAVE_SBRK` configure check guards the one `sbrk` call.

`bigmeta.c`'s option table now describes itself (`name -> tag`) and a 30-line
`getoption()` reads it, accepting the same four spellings `getopt_long_only()`
did. That drops the getopt dependency rather than shimming it, and leaves one
code path for every platform.

`getrusage()` is built on `GetProcessTimes`, which reports kernel and user CPU
time in 100 ns ticks — exactly what `ru_stime`/`ru_utime` mean — so
`tst_chunks3`'s measurement stays CPU time and stays comparable with the POSIX
platforms.

One ordering detail cost half an hour and is worth recording: `<winsock2.h>` must
be reached before anything pulls in `<windows.h>`, and `XGetopt.h` includes
`<windows.h>` without `WIN32_LEAN_AND_MEAN`. Put the getopt include first and you
get several hundred `sockaddr` / `timeval` / `fd_set` redefinition errors out of
the Windows SDK.

#### Four more bugs, only visible once the files compiled

Making `nc_perf` build on Windows made `tst_files3` and `tst_files2` *run* there
for the first time, and both failed. The first three faults are real on any
platform without `/proc` or with a small default stack; Linux has both, which is
why none had ever been seen.

* `tst_files3.c` `main()` declared `float data[X_LEN * Y_LEN * Z_LEN]` — an
  automatic array of **3.75 MB**. MSVC reserves a 1 MB stack, so the program died
  with `STATUS_STACK_BUFFER_OVERRUN` before printing a line. It is over musl's
  128 KB default too.
* `tst_files2.c`, `tst_files3.c` and `tst_mem.c` each carry a copy of
  `get_mem_used2()`, and all three call `fclose(pf)` **outside** the `if (pf)`
  branch — `fclose(NULL)` wherever `/proc/<pid>/statm` does not exist, which has
  always included macOS. Undefined behaviour; it crashes with the Microsoft
  runtime.
* `tst_files2.c` `get_mem_used1()` shells out to `ps -o size= <pid>`. The `ps` a
  Windows shell environment provides rejects `-o`, so the redirect file came out
  empty, `sscanf` did not assign, and `*mem_used` was printed from an
  uninitialised stack slot — with 20 lines of `ps: unknown option -- o` per run
  on the way.
* `nc_perf_tst_create_files` writes the files `run_bm_test1`, `run_bm_test2` and
  `run_bm_elena` read, and nothing declared the dependency, so under `ctest -j`
  a reader could run while the writer was still writing. `bm_file` then reaches a
  file mid-rewrite and returns the netCDF error **silently** — its `return ret`
  prints nothing — so the log ends mid-table with no message and it looks like
  anything but a race. This is the one the workflow driver has been patching in
  by hand since run 32976716550; it now goes upstream as a `DEPENDS` block, so
  the driver's local patch can eventually be dropped.

### 2. Windows shared memory is fully committed against the paging file

`context-transport-primitives/src/system_info.cc`, `CreateNewSharedMemory`:

```cpp
fd.windows_fd_ =
    CreateFileMappingA(INVALID_HANDLE_VALUE,   // use paging file
                       nullptr, PAGE_READWRITE,
                       0, static_cast<DWORD>(size),
                       win_name.c_str());
```

`INVALID_HANDLE_VALUE` asks for a pagefile-backed section, and a section created
without `SEC_RESERVE` is `SEC_COMMIT`: **the whole size is charged against the
system commit limit the moment the section exists**, before a byte is written.

Neither POSIX branch of the same function behaves that way. Linux uses
`memfd_create()` + `ftruncate()`; macOS/BSD use a regular file plus `ftruncate()`.
Both are sparse and charge per page actually touched. So this is a Windows-only
divergence inside a function whose other two branches already got it right — and
the `clio_runtime.yaml` the workflow ships is identical on all three platforms.

`IpcManager::ClientInit()` creates a per-process segment of
`memory.client_data_segment_size` plus a 32 MB metadata overhead. The workflow
sets that to 512 MB, so **every process that calls `ClientInit` charges 544 MB**,
used or not, on top of the runtime's own segments.

Run the netCDF-C suite at `ctest -j4` on a 16 GB runner and the commit limit is
reached. What happens then is why this took a while to find — not one of the
resulting messages names the cause:

| what the log says | what it actually was |
| --- | --- |
| `shm_open failed: Resource temporarily unavailable` | `CreateFileMapping` returned `ERROR_COMMITMENT_LIMIT`; see [defect 3](#3-and-the-message-that-sent-everyone-the-wrong-way) |
| `Assertion failed: The paging file is too small for this operation to complete. (…zeromq…thread.cpp:57)` | ZeroMQ could not create a thread |
| `H5FL__malloc(): memory allocation failed for chunk` | HDF5 could not allocate a chunk (`tst_h_vars2`) |
| `Sorry! Unexpected result, … tst_strided_write.c, line: 160` | that line is `if (!readbuf) ERR;` — the test's own 378 MB `malloc()` returned NULL |
| `Exit code 0xc0000409` | `STATUS_STACK_BUFFER_OVERRUN` — an abort, from one of the above |
| `child_copy: cygheap read copy failed … Win32 error 299`, `CreateFileMapping cygpid…, Win32 error 1455`, `fork: retry: Resource temporarily unavailable` | Git-Bash could not fork; 1455 *is* `ERROR_COMMITMENT_LIMIT` |
| a shell test that failed in 0.1 s with **no output at all** (`ncdump_tst_fileinfo`, `ncdump_test_scope`) | the same fork failure, before the script printed anything |

Every one of the 23 CLIO-only failures on the published Windows page is in that
table. The commit limit is a machine-wide resource, which is why processes that
never touch CLIO fail too.

**Fix:** back the section with a sparse file in the per-user directory
`GetMemfdDir()` already provides — exactly what the macOS/BSD branch does, and
the Windows branch of `GetMemfdDir()` already existed. The section keeps its
`Local\<base>` name, so `OpenSharedMemory()` and `SharedMemoryExists()` are
untouched and cross-process attach by name is unchanged; `FILE_ATTRIBUTE_TEMPORARY`
keeps the pages in memory unless the system is genuinely short of it, so this is
not a trip to the disk. The section holds its own reference to the file, so the
file handle is closed immediately and `File` stays a one-handle union.

Two more defects in the same pair of functions came along with it:

* **Sizes ≥ 4 GiB were silently truncated.** The high-order DWORD was hard-coded
  `0` and the low-order one was `static_cast<DWORD>(size)`, so a 4 GiB segment
  became a 0-byte one. The call succeeded; the corruption would show up later.
* **`DestroySharedMemory()` was an empty branch on Windows.** Both POSIX branches
  `unlink()` the segment, and `PosixShmMmap::shm_init()` calls it to clear a stale
  one before creating, so on Windows that call had never done anything.

### 3. …and the message that sent everyone the wrong way

`posix_shm_mmap.h` reported the failure as:

```cpp
char *err_buf = strerror(errno);
HLOG(kError, "shm_open failed: {}", err_buf);
```

The function is not `shm_open()` on *any* platform — it is `memfd_create` on
Linux, `open` on macOS and `CreateFileMappingA` on Windows — and the Win32 calls
do not set `errno`, so what got printed was whatever `errno` happened to hold.
In practice that came out as "Resource temporarily unavailable", i.e. `EAGAIN`,
which reads as transient and retryable. The real condition was
`ERROR_COMMITMENT_LIMIT`: neither transient nor retryable.

**Fix:** `SystemInfo::GetLastSharedMemoryError()`, rendering `GetLastError()`
through `FormatMessage` on Windows and `strerror(errno)` on POSIX, and a message
that names the segment and its size:

```
could not create shared memory segment clio_980_0 of 570425344 bytes:
The paging file is too small for this operation to complete (Win32 error 1455)
```

### 4. Two ZeroMQ failures, one of them still open

The one test still failing in both CLIO variants, `ncdump_tst_nccopy5`, dies with:

```
Bad file descriptor (C:cpkguildtrees\zeromq\src4.3.5-…\src\epoll.cpp:73)
```

That is the `errno_assert (rc != -1)` after `epoll_ctl(EPOLL_CTL_ADD)` in
`zmq::epoll_t::add_fd()` — the socket handed to the poller was never created.
ZeroMQ's assertion aborts the client, so the application dies with no CLIO-level
message at all.

It is **not** a consequence of the commit-limit defect and **not** a regression
from any patch here: I rebuilt clio-core `dev` unpatched specifically to check,
and it reproduces identically, 2 for 2, on a machine with 22 GB of commit
headroom free. It is deterministic in the suite (7 for 7 now) and always the same
command — `tst_chunking` writing a deflate-chunked file into a freshly created
subdirectory — but it does **not** reproduce when that command is run on its own
in the same directory with the same filename, nor in a tight loop of twelve, nor
with the preceding client sequence replayed by hand. Root cause unknown; filed as
[iowarp/clio-core#1064](https://github.com/iowarp/clio-core/issues/1064).

#### A second one, found while chasing the first

Reusing one `clio_run` across several suite runs looked at first like the same
bug getting worse. It is a different one. Counting
`[ClientPool] Creating new persistent connection` lines in the daemon log against
the first failure:

```
failed after 1024 connections
```

1023 succeed; the 1024th and every one after it fail — 591 times in that log:

```
[ClientPool] Failed to dial 127.0.0.1:51913:
    ZeroMqTransport(DEALER) failed to connect to 'tcp://127.0.0.1:51913': not a socket
[ConnCache] Failed to dial back to 127.0.0.1:51913 (id=POE:8856:0)
RecvIn: TCP client 8856 has no dial-back route — response undeliverable
SendOut: No response transport for mode 0 pid 8856
```

`IpcManager::GetOrCreateClient()` inserts one owning `TransportPtr` into
`client_pool_` per `addr:port` and **nothing ever removes it** —
`ClearClientPool()` is called only at shutdown. Every client that has ever
connected leaves a DEALER behind for the life of the daemon, and each picks a
fresh ephemeral port so the keys never collide. All of them live on the shared
context from `ZeroMqTransport::GetSharedContext()`, which sets `ZMQ_IO_THREADS`
and `ZMQ_BLOCKY` but never `ZMQ_MAX_SOCKETS` — so the limit is ZeroMQ's default
of 1023.

Once dial-back fails the response is dropped (`response_transport_ = nullptr`)
and the client waits forever: on such a daemon `ncdump_tst_ncgen4` hit
`***Timeout 1200.02 sec`. Filed as
[iowarp/clio-core#1065](https://github.com/iowarp/clio-core/issues/1065).

**These two are not the same defect**, which is worth stating because they look
alike from the outside — both end in an invalid ZeroMQ socket, and I merged them
myself before the numbers separated them. A single suite run opens about 850
connections, comfortably under the cliff. The runs measured above each got a
**freshly started `clio_run`** (as `nc4_clio_test.sh` does in CI), and their
daemon logs show **842 and 846 connections and zero dial-back failures** — and
`ncdump_tst_nccopy5` still fails. So #1064 is real on a healthy daemon, and #1065
only bites one that has already served ~1024 clients.

**Why there is no fix here for #1065.** Bounding the pool and evicting is not
safe as the code stands: `GetOrCreateClientByIdentity()` hands the raw
`Transport*` to `future_shm->response_transport_`, which another worker uses
later, outside `client_pool_mutex_`. Destroying a pooled transport while a future
still points at it is a use-after-free, so eviction needs the response path to
hold a `shared_ptr` first — a lifetime decision for the clio-core maintainers
rather than something to bolt on from outside.


### 5. A cosmetic one: HDF5 reports an error that did not happen

Under `HDF5_DRIVER=clio_vfd` every `H5Fopen` in the run printed:

```
HDF5-DIAG: Error detected in HDF5 (2.3.0):
  #000: src/H5Pfapl.c line 1546 in H5Pget_driver_info(): can't get driver info
    major: Property lists
    minor: Can't get value
```

`H5Pget_driver_info()` pushes `H5E_CANTGET` whenever the peek returns NULL. NULL
is not necessarily a failure there: a driver that registered no driver-specific
properties leaves `driver_info` NULL, which is exactly what
`H5Pset_driver_by_name()` and the `HDF5_DRIVER` environment variable produce —
and both the function's own header comment and its entry in `H5Ppublic.h` say
that case returns NULL *with no error pushed*. The sibling
`H5Pget_driver_config_str()` already handles it correctly, and HDF5's own
`H5FDmulti.c` calls `H5Pget_driver_info()` in the same pattern in four places.

Verified with a five-line reproducer: `H5Pset_driver_by_name(fapl, "sec2", NULL)`
then `H5Pget_driver_info(fapl)` leaves one error on the stack before the patch
and none after, with the same NULL return either way.

This did not fail any test here — `tst_h_vars2` failed for the memory reason
above — but it corrupts any test that compares stderr against a reference, and it
tells anyone debugging a VFD that something went wrong when nothing did.

**Fix:** drop the wrapper `HGOTO_ERROR` and assign the result. The two genuine
failures still report themselves from inside `H5P_peek_driver_info()`.

## Issues and pull requests

| defect | issue | pull request |
| --- | --- | --- |
| netCDF-C: `nc_perf` does not build with MSVC | [Unidata/netcdf-c#3445](https://github.com/Unidata/netcdf-c/issues/3445) | [#3446](https://github.com/Unidata/netcdf-c/pull/3446) |
| clio-core: Windows shm fully committed against the paging file | [iowarp/clio-core#1061](https://github.com/iowarp/clio-core/issues/1061) | [#1063](https://github.com/iowarp/clio-core/pull/1063) |
| clio-core: shm failures reported with `strerror(errno)` | [iowarp/clio-core#1062](https://github.com/iowarp/clio-core/issues/1062) | [#1063](https://github.com/iowarp/clio-core/pull/1063) |
| clio-core: client aborts in ZeroMQ `epoll_ctl` with `EBADF` | [iowarp/clio-core#1064](https://github.com/iowarp/clio-core/issues/1064) | *open — not root-caused* |
| clio-core: the runtime's client pool never releases a connection | [iowarp/clio-core#1065](https://github.com/iowarp/clio-core/issues/1065) | *open — needs a lifetime change first* |
| HDF5: `H5Pget_driver_info()` pushes an error on a documented normal return | [HDFGroup/hdf5#6651](https://github.com/HDFGroup/hdf5/issues/6651) | [#6652](https://github.com/HDFGroup/hdf5/pull/6652) |

Branches on the forks:
[`hyoklee/netcdf-c:fix/nc-perf-msvc-portability`](https://github.com/hyoklee/netcdf-c/tree/fix/nc-perf-msvc-portability),
[`hyoklee/core:fix/win-shm-commit-charge`](https://github.com/hyoklee/core/tree/fix/win-shm-commit-charge),
[`hyoklee/hdf5:fix/pget-driver-info-spurious-error`](https://github.com/hyoklee/hdf5/tree/fix/pget-driver-info-spurious-error).

## Reproducing on a developer Windows box

The workflow's own driver does the work:

```
bash .github/scripts/nc4_clio_test.sh \
  --hdf5-src /c/src/hdf5 --netcdf-src /c/src/netcdf-c --clio-src /c/src/clio-core \
  --work-dir /c/src/nc4-clio-work --results-dir /c/src/nc4-clio-results
```

Three things have to be pointed somewhere else first. None of them is a defect in
any of the three projects, and all three are easy to trip over.

* **`m4`.** netCDF-C generates `libsrc/attr.c` and friends from `.m4` sources and
  refuses to configure without it. Any GNU m4 will do — a Cygwin or MSYS2 one is
  fine — but hand it to CMake as `-DNC_M4=C:/cygwin64/bin/m4.exe` rather than
  putting that directory on `PATH`: both distributions ship a `link.exe` that
  would shadow MSVC's linker. The workflow does exactly this through `$NC_M4`.

* **A user-wide vcpkg MSBuild integration.** This one cost the most. If anyone has
  ever run `vcpkg integrate install`, `%LOCALAPPDATA%\vcpkg\vcpkg.user.props`
  injects that tree's `include` directory into the compile line of **every** MSVC
  project on the machine and runs `applocal.ps1` to copy its DLLs next to every
  executable built. If that tree has an `hdf5` port installed — mine had HDF5
  2.1.1 — then netCDF-C's tests compile against *that* `hdf5.h` and get *that*
  `hdf5.dll` copied beside them, and 18 tests abort inside `H5check_version`:

  ```
  Warning! ***HDF5 library version mismatched error***
  Headers are 1.14.6, library is 2.1.1
  ```

  All of `h5_test`, plus `nc_test4_tst_h_transient_types`, `tst_interops_dims` and
  `tst_virtual_datasets`. It looks exactly like a broken build of HDF5. Set
  `VCPkgLocalAppDataDisabled=1` in the environment (the props import is
  conditioned on it) or run `vcpkg integrate remove`, and delete any `hdf5.dll`,
  `szip.dll` and `zlib1.dll` already copied into the build tree.

* **A vcpkg prefix on `CMAKE_PREFIX_PATH`.** The same trap by a different route,
  and the direct analogue of the conda warning on the
  [macOS page](NetCDF-C-CLIO-Tests-macOS-Fixes): netCDF-C adds every
  `CMAKE_PREFIX_PATH` entry's `include` to its *global* `-I` list, so a vcpkg tree
  with an `hdf5` port installed supplies `hdf5.h` ahead of the one under test.
  Give zlib its own minimal prefix — `include/zlib.h`, `include/zconf.h`,
  `lib/zlib.lib`, `bin/zlib1.dll` — and pass only that plus the HDF5 install:
  `-DZLIB_ROOT=<zlib-prefix> -DCMAKE_PREFIX_PATH=<hdf5-install>;<zlib-prefix>`,
  with `-DENABLE_BLOSC=OFF -DENABLE_BZ2=OFF`.

  This is worth flagging for the workflow itself. In CI it is safe today only
  because the job installs `zlib:x64-windows` and nothing else into
  `$VCPKG_INSTALLATION_ROOT`; the driver's ABI gate (`check_links_our_hdf5`)
  verifies which `hdf5.dll` the clio *plugins* will resolve, but nothing checks
  that netCDF-C's own tests **compiled** against the HDF5 they link. If an `hdf5`
  port ever lands in that tree, the failure will present as a large block of
  aborting baseline tests rather than as a configuration problem.

The `nc_perf` test-order caveat from the macOS page no longer applies: the
`DEPENDS` block is part of the netCDF-C pull request above, so a developer
checkout gets it too.

## What was *not* wrong

Worth recording, because each was a plausible first guess:

* **Not a CLIO correctness bug.** Not one of the 23 CLIO-only failures was a
  wrong answer. `tst_strided_write`'s "Unexpected result" at line 160 is
  `if (!readbuf) ERR;` — a NULL `malloc` return, not bad data.
* **Not the missing Windows VFD port.** The header comment in
  `nc4-clio-test-win.yml` says clio-core gates `add_subdirectory(vfd)` behind
  `if(UNIX AND CLIO_CTE_ENABLE_VFD)`, that the Windows port is on the
  `fs-descriptor-windows` branch, and that the VOL does not compile with MSVC
  either. None of that is true any more: `dev` gates the VFD on
  `CLIO_CTE_ENABLE_VFD` alone, and both adapters build with MSVC today. Run #10
  already contradicted the comment — it ran all three variants — and the
  `--allow-adapter-build-failure` note about PR #950 in `nc4_clio_test.sh` is
  stale for the same reason. **Both are worth correcting in the workflow.**
* **Not the macOS defects.** The clio-core patches from the macOS round
  ([#1057](https://github.com/iowarp/clio-core/pull/1057),
  [#1058](https://github.com/iowarp/clio-core/pull/1058)) are still open and are
  *not* in `dev`, so their per-operation round trips are present here too. They
  cost wall clock on Windows — but far less than on the Intel Mac: `tst_files4`'s
  32768 open/close cycles took 88 s here against a kill at the 1200 s cap there,
  and `clio_vol` finished the whole suite in 5m23s.
* **Not something a bigger `--test-timeout` would fix.** Only one Windows failure
  was a timeout (`nc_test4_tst_atts`), and it timed out because the process could
  not allocate, not because it was slow.
* **Not a flaky runner.** Every failure reproduced locally and deterministically.

And one thing I got wrong on the way, recorded because the shape of the mistake
is worth more than the conclusion: I first reported the `epoll.cpp:73` abort and
the socket-pool exhaustion as one defect, because both end in an invalid ZeroMQ
socket and both showed up in the same run. Giving each variant a fresh daemon
separated them — 842 connections and zero dial-back failures, and the abort still
there. Two symptoms that rhyme are not evidence of one cause.
