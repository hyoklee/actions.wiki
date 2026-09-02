# Why every Windows failure happens — and the fixes

Root-cause analysis for all 35 failures on
[NetCDF-C CLIO Tests — Windows](NetCDF-C-CLIO-Tests-Windows) (4 baseline plus 7
*Not Run*, 12 `clio_vfd`, 19 `clio_vol`), reproduced and fixed locally on
Windows 11 with MSVC 19.x (Visual Studio 18) against the same three trees
`.github/workflows/nc4-clio-test-win.yml` builds.

A second round, added below at [The eleven tests Windows never ran](#the-eleven-tests-windows-never-ran),
covers a different problem: after those 35 failures were fixed the Windows run
was green at **204 of 204** while Linux and macOS were green at **215 of 215**.
Eleven tests were never registered on Windows at all, so nothing in the ctest
output said they were missing. They all run now, and the 215 test *names* match
Linux exactly.

A third round, at [The last failure: `nc_test_run_mmap`](#the-last-failure-nc_test_run_mmap),
covers the single row that registering those eleven tests exposed. Run #20 came
back 214 of 215 in all three variants — the *same* test failing in the baseline
too, so not a CLIO defect. It is a line-ending mismatch in a test script, not an
mmap bug.

It is fixed, and [run #21](https://github.com/hyoklee/actions/actions/runs/33657246298)
is **215 of 215 in all three variants** — the first fully green Windows run.

A fourth round, at [Two more, from netCDF-C's own Windows CI](#two-more-from-netcdf-cs-own-windows-ci),
steps outside this suite. netCDF-C's own `NetCDF-C CMake CI - Windows` job — a
wider build, 235 tests — was failing two tests that the CLIO suite never
registers. Neither reproduces on a developer Windows box, and in both cases
what differs is a tool *around* the test rather than anything netCDF does.
Both are fixed and merged, and that job is now **235 of 235**.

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

## The eleven tests Windows never ran

Every defect above is about a test that ran and failed. This one is about tests
that were never registered, which is a harder thing to notice: once `nc_perf`
built, the Windows page read **204 passed, 0 failed, 0 skipped of 204** and the
Linux and macOS pages read **215 of 215**. A green run on a suite five percent
smaller looks exactly like a green run.

Diffing the two platforms' JUnit output names the eleven:

| test | gate in the source | what was actually in the way |
| --- | --- | --- |
| `ncdump_test_unicode_directory` | `if(NOT ISMINGW)` | `ISMINGW` is a false positive under MSVC |
| `ncdump_test_unicode_path` | `if(NOT ISMINGW)` | same |
| `ncdump_tst_output` | `if(NOT MSVC AND NOT MINGW)` | pre-VS2015 exponent padding |
| `ncdump_tst_nccopy3` | `if(NOT MSVC AND NOT MINGW)` | same |
| `ncdump_tst_netcdf4` | `if(NOT MSVC AND NOT MINGW)` | same |
| `nc_test4_tst_camrun` | `IF(NOT WIN32)` | unguarded `<unistd.h>`, then `fclose(NULL)` |
| `nc_test4_tst_interops5` | `IF(NOT WIN32)` | two variable-length arrays |
| `nc_test_tst_utf8_validate` | `IF(NOT WIN32)` | invalid-UTF-8 test data as raw source bytes |
| `unit_test_tst_nclist` | `IF(NOT WIN32)` | internal symbols not exported from the DLL |
| `unit_test_tst_nc4internal` | `IF(NOT WIN32)` | same |
| `nc_test_run_mmap` | `IF(BUILD_MMAP)` | `NETCDF_ENABLE_MMAP` forced off on WIN32 |

Ten of the eleven are an `IF(NOT WIN32)` or `IF(NOT MSVC)` in some
`CMakeLists.txt`, and the comments beside them describe the state of Visual
Studio in 2017-2019. Two of the gates are simply wrong today, three name a real
obstacle that took one line to remove, and two name a genuine design question.
They are worth separating.

### 6. `ISMINGW` is true for an MSVC build started from Git Bash

`CMakeLists.txt` derives the platform from `uname -s`:

```cmake
find_program(UNAME NAMES uname)
if(UNAME)
  getuname(osname -s)
  ...
if(osname MATCHES "MINGW.*" OR osname MATCHES "MSYS.*")
  set(ISMINGW yes)
  set(MINGW yes)
endif()
```

`uname -s` under Git for Windows answers `MINGW64_NT-10.0-22621`. That is a fact
about the shell, not about the compiler — and `nc4-clio-test-win.yml` runs its
build step with `shell: bash`, so every CI configure this suite has ever done
took that branch. A CI-shaped `CMakeCache.txt` says so outright:

```
BUILDNAME:STRING=MINGW64_NT-10.0-22621-3.3.6-bec3d608-341.x86_64-x86_64
```

Setting CMake's own `MINGW` from the same test makes the mistake spread:
anything written `if(NOT MINGW)` in any subdirectory drops out too, silently.
The visible casualties are the two ncdump unicode tests.

**Fix:** `if(NOT MSVC AND (osname MATCHES ...))`. Trust the toolchain, not the
shell that started it.

Two lines in the `if(MSVC)` block just below have never done anything either:

```cmake
if(MSVC)
  set(GLOBAL PROPERTY USE_FOLDERS ON)              # sets a variable named GLOBAL
  target_compile_options(netcdf PRIVATE "/utf-8")  # `netcdf` is created ~1300 lines later
endif()
```

`liblib/` creates the `netcdf` target long after this point in the file, so
`/utf-8` had never been applied to anything. The first line sets a variable
called `GLOBAL` rather than the `USE_FOLDERS` property.

### 7. `ncgen` cannot create a file the ANSI code page cannot spell

This is what makes the two unicode tests worth *running* rather than merely
registering. The moment they exist, they fail:

```
$ ncgen -3 -b -o "tst_utf8_海.nc" ref_tst_utf8.cdl
ncgen: Invalid argument
	(ncgen/genbin.c:genbin_netcdf:61)
```

`NCPATHDEBUG=1` shows the name is already gone before any netCDF-C code sees it:

```
>>> NCpathcvt: inparsed=Path{kind=6 drive='0' path=|tst_utf8_?.nc|}
```

Git Bash starts the child with a UTF-16 command line. The UCRT transcodes that
into `argv` through the process's ANSI code page **before `main()` runs**, and a
character the code page cannot represent becomes a literal `?` — an illegal
character in a Windows file name, hence `EINVAL`. No amount of work inside
`NCpathcvt()` can recover a byte that was replaced before the call.

netCDF-C already anticipates the fix. `libdispatch/dpathmgr.c` carries
`#ifdef WINUTF8 … if(acp == CP_UTF8)` fast paths on every entry point, waiting
for a `GetACP()` that returns UTF-8.

**Fix:** an application manifest declaring `activeCodePage UTF-8`, merged into
the manifest the linker already embeds:

```cmake
set(CMAKE_EXE_LINKER_FLAGS
    "${CMAKE_EXE_LINKER_FLAGS} /MANIFEST:EMBED /MANIFESTINPUT:${NC_UTF8_MANIFEST}")
```

`argv`, the ANSI CRT file calls and `GetACP()` all become UTF-8; no target needs
individual wiring and no `mt.exe` step is added. Windows 10 1903 or later, and
older systems ignore the setting and behave exactly as before.

Two details cost time and are worth recording:

* The manifest is XML, so a `--` inside an XML comment makes `mt.exe` reject the
  whole file with `c1010070: Failed to load and parse the manifest` — which it
  then reports as `LNK1327: failure during running mt.exe` on **every**
  executable in the tree, and not as anything to do with the file you just
  wrote.
* The fix is verifiable without a rebuild. Embed the manifest into a copy of the
  existing `ncgen.exe` with
  `mt.exe -manifest utf8.manifest -outputresource:ncgen_utf8.exe;1` and run it;
  the CJK-named file appears.

### 8. The three ncdump exclusions are eight years stale

```cmake
if(NOT MSVC AND NOT MINGW)
  add_sh_test(ncdump tst_output)
  add_sh_test(ncdump tst_nccopy3)
  # Known failure on MSVC; the number of 0's padding
  # is different, but the result is actually correct.
  if(USE_HDF5)
    add_sh_test(ncdump tst_netcdf4)
  endif()
endif()
```

The comment is accurate about the cause: the pre-VS2015 C runtime padded
`printf` exponents to three digits (`1e+009` where C99 wants `1e+09`), so the
`.cdl` comparisons failed on formatting alone. The UCRT has been C99-conformant
since VS2015. Run the three scripts by hand against a current MSVC build and all
three exit 0 with no diff.

**Fix:** delete the gate. That is the whole change for three of the eleven.

### 9. Three ordinary portability bugs, and a fourth copy of a known one

* `nc_test4/tst_camrun.c` includes `<unistd.h>` unguarded, for nothing but
  `getpid()`.
* `nc_test4/tst_interops5.c` sizes `short amat[nrowCur][ncolCur]` from `hsize_t`
  variables — variable-length arrays, which MSVC does not implement. Both bounds
  are compile-time constants in fact, so naming them as macros removes the VLA
  without changing a byte of behaviour.
* `nc_test/tst_utf8_validate.c` carries its cases as raw bytes, and most of
  those cases are *deliberately invalid* UTF-8. A compiler that transcodes
  string literals from a source character set cannot carry them through: MSVC
  rejects the file under `/utf-8` (`C2001: newline in constant`, because an
  invalid lead byte swallows the closing quote) and silently rewrites the bytes
  through the ANSI code page without it — which would have been the worse
  outcome, because the test would then have passed while asserting things about
  data it was no longer testing. Rewriting all 648 high bytes as three-digit
  octal escapes makes the file pure ASCII and byte-identical on every compiler.
  Octal escapes are fixed length, so a following digit cannot extend them; `\x`
  escapes are greedy and would not have been safe here.

And one that only appeared once `tst_camrun` ran: its `get_mem_used2()` calls
`fclose(pf)` **outside** the `if (pf)` branch — `fclose(NULL)` on any platform
without `/proc`, which has always included macOS. The Microsoft runtime
fail-fasts on it, so the test died with `0xC0000409` before printing a line.
This is the fourth copy of the identical bug; the other three were fixed in
`nc_perf/tst_files2.c`, `tst_files3.c` and `tst_mem.c` in the round above.

### 10. The two unit tests need internal symbols out of the DLL

`unit_test/CMakeLists.txt` is explicit about why these were excluded:

> Currently (August 21, 2019): Some tests will not work with Visual Studio. The
> unit tests are for internal netCDF functions, so we don't want to make them
> external, which would be required to run on Windows.

That is a correct statement of the trade, and the trade is smaller than it
sounds. `tst_nclist` and `tst_nc4internal` between them reach 23 symbols: the
`NC` list and `free_NC`/`new_NC` in `nc.h`, sixteen `nc4_*` entry points in
`nc4internal.h`, and the `NC3_dispatch_table` pointer in `ncdispatch.h`. On
Linux and macOS all 23 already leave the shared object, because default
visibility exports everything; only Windows needs the declaration to say so.
`EXTERNL` expands to plain `extern` off Windows, and all three headers are
internal — nothing installed changes.

`NC3_dispatch_table` is the interesting one: it is a *data* symbol, and a plain
`extern` data reference cannot be fixed up through an import library at all, so
that declaration in particular has to carry `dllimport`.

The alternative is `WINDOWS_EXPORT_ALL_SYMBOLS` on the `netcdf` target — the
exact Windows analogue of what Linux does by default, and it needs no header
edits. But it exports everything rather than 23 things, and it draws `LNK4197`
for every symbol that already carries an explicit `dllexport`. 23 `EXTERNL`s is
the smaller change and says what it means.

### 11. `mmap` on Windows, and three bugs in `mmapio.c`

`NETCDF_ENABLE_MMAP` was `cmake_dependent_option(… ON "NOT WIN32" OFF)`, so
`libsrc/mmapio.c` was never compiled on Windows and `nc_test/run_mmap.sh` was
the one test in the suite Windows was missing outright rather than excluding by
name.

The port is smaller than "implement mmap on Windows" suggests, because
`mmapio.c` uses very little of it: an anonymous private mapping, a file-backed
`MAP_SHARED` mapping, and `munmap`. No `mprotect`, no `msync` — `MAP_SHARED`
writes are coherent with the file on Windows as they are on POSIX — and no
partial unmapping. A 115-line `libsrc/ncwinmmap.h` supplies that slice over
`CreateFileMapping`/`MapViewOfFile`.

One design note: the anonymous case goes through a section object too, rather
than `VirtualAlloc`, so that a single `UnmapViewOfFile` releases either kind and
`munmap()` does not have to remember which it was. The section handle is closed
as soon as the view exists, because the view holds its own reference.

That is the same `CreateFileMapping(INVALID_HANDLE_VALUE, …)` that
[defect 2](#2-windows-shared-memory-is-fully-committed-against-the-paging-file)
indicts in clio-core, and the difference is worth stating so the two are not
confused: there the sections are 544 MB each and are never written, here the
mapping *is* the file's data and is a few pages. Fully committing memory you are
about to fill is what an anonymous mapping means.

Making the file compile turned up three bugs in it, none Windows-specific. All
three bite on any platform without glibc's `mremap()`, which includes macOS:

* `mmapio_pad_length()` grows the region with
  `mmap(NULL, newsize, mmapio->mapfd >= 0 ? (PROT_READ|PROT_WRITE) : (PROT_READ), MAP_SHARED, mmapio->mapfd, 0)`.
  `mapfd` is `-1` for a non-persist (diskless) file, so that asks for a shared
  mapping of file descriptor −1, read-only, to hold a file that is about to be
  written.
* The same function extends the backing file with
  `write(mmapio->mapfd, "", mmapio->alloc)` — `alloc` bytes read out of a
  one-byte string literal. One byte at `newsize-1` is what extends a file, and
  one byte is what the create path had always written.
* Failure is tested as `== NULL`, and no `mmap()` returns NULL; `MAP_FAILED` is
  `(void*)-1`. The non-persist create path does not test at all — it stores into
  `memory[0]` "to test writing of the mmap'd memory", which on a failed mapping
  is a dereference of −1.

### The result

Same machine, same HDF5 and clio-core builds, netCDF-C configured exactly as
`nc4-clio-test-win.yml` configures it, `ctest -j4 --timeout 1200`:

| | before | after |
| --- | ---: | ---: |
| tests registered | 204 | **215** |
| passed | 204 | **215** |
| failed | 0 | **0** |

215 is not merely the same *count* as Linux and macOS. Diffing the two JUnit
files in both directions, the sets of 215 test names are identical.

Under the CLIO variants the same 215 register and run. `clio_vfd` came back
214/215 on this local run, the one failure being `ncdump_tst_nccopy5` aborting
in ZeroMQ at `epoll.cpp:73` — [defect 4](#4-two-zeromq-failures-one-of-them-still-open),
still open, and present with and without any of these patches.

The same seven commits were also measured against **pure `Unidata/netcdf-c`
main** — not the fork — to keep the two rounds separable, since `nc_perf` is
not upstream. There the run is 215 registered, 202 passed, 13 failed, and every
one of the 13 is in `nc_perf/`: all eleven newly registered tests pass, and
nothing outside `nc_perf` fails. That is the evidence behind
[Unidata/netcdf-c#3449](https://github.com/Unidata/netcdf-c/pull/3449).

**#3449 was closed by WardF on 2026-09-01**, without a comment or a review —
the same way [#3446](https://github.com/Unidata/netcdf-c/pull/3446) was closed
the day before. Nothing upstream carries any of this. The branch is still
maintained and now carries all ten commits, the three later fixes included, so
it is ready if the PR is ever reopened; a closed PR does not pick up pushes, so
#3449 itself still displays only the original seven.

The updated branch was then run through netCDF-C's own
`NetCDF-C CMake CI - Windows`, [run 33664301453](https://github.com/hyoklee/netcdf-c/actions/runs/33664301453):
**235 of 235**, with `ncdump_test_unicode_directory`,
`unit_test_run_dfaltpluginpath` and `nc_test_run_mmap` all passing. That is the
ten commits sitting on **upstream** `main`, not on the fork, so the three
test-harness fixes are green against a tree with none of the fork's other
patches in it.

## The last failure: `nc_test_run_mmap`

Registering the eleven missing tests raised the Windows count from 204 to 215 and
brought one failure with it. [Run #20](https://github.com/hyoklee/actions/actions/runs/33551127389)
is 214/215 in `baseline`, `clio_vfd` and `clio_vol` alike:

| variant | tests | passed | failed |
| --- | ---: | ---: | ---: |
| `baseline` | 215 | 214 | 1 |
| `clio_vfd` | 215 | 214 | 1 |
| `clio_vol` | 215 | 214 | 1 |

The same test in all three, including the stock stack. That alone settles the
attribution: this is netCDF-C on Windows, and neither the CLIO VFD nor the VOL is
implicated.

### What the log actually says

```
*** Testing create: file=tst_mmap3.nc mode=NC_NETCDF3|NC_CLOBBER|NC_PERSIST|NC_MMAP
*** testing diskless file with two growing record variables, with attributes added...ok.
*** Tests successful!
1,32c1,32
< netcdf tst_mmap3 {
< dimensions:
< 	Time = UNLIMITED ; // (10 currently)
...
---
> netcdf tst_mmap3 {
> dimensions:
> 	Time = UNLIMITED ; // (10 currently)
...
```

Two things are worth reading closely. `tst_diskless3` prints **`*** Tests
successful!`** before the diff runs — the mmap write path did its job. And the
diff reports *all* 32 lines as changed while the two sides are, character for
character, the same text. A whole-file diff of identical-looking content is
almost always line endings.

It is. `nc_test/run_mmap.sh` compares a file `ncdump` just wrote against a
reference file that came out of the checkout:

```sh
${NCDUMP} $FILE3 >tst_diskless3_mmap_create.cdl
diff ${srcdir}/ref_tst_diskless3_create.cdl tst_diskless3_mmap_create.cdl
```

`ncdump.exe` writes stdout in text mode, so the generated CDL is CRLF.
`ref_tst_diskless3_create.cdl` is whatever Git produced: CRLF under
`core.autocrlf=true`, LF under `false`. CI clones with `false`. Every line then
differs by a trailing `\r`.

That asymmetry is why this is invisible on a developer box. Git for Windows
defaults `core.autocrlf` to `true`, so a local checkout hands the test CRLF on
both sides and it passes. Nothing about the machine, the compiler or the HDF5
stack differs — only how the reference file was checked out.

### Reproducing it without CI

Force the CI condition by stripping CR from the reference files and pointing
`srcdir` at the copy:

```
mkdir /tmp/lfsrc && cp nc_test/*.cdl /tmp/lfsrc/
for f in /tmp/lfsrc/*.cdl; do tr -d '\r' < "$f" > "$f.tmp" && mv "$f.tmp" "$f"; done
srcdir=/tmp/lfsrc bash nc_test/run_mmap.sh
```

That gives back the exact `1,32c1,32` from CI.

### The fix

`run_mmap.sh` is the only comparison in `nc_test/` that calls bare `diff`.
`run_diskless.sh`, `run_diskless2.sh`, `run_inmemory.sh`, `test_byterange.sh` and
every script in `ncdump/` already pass `-b -w`, for precisely this reason. Two
lines bring `run_mmap.sh` into line with its neighbours:

```diff
-diff ${srcdir}/ref_tst_diskless3_create.cdl tst_diskless3_mmap_create.cdl
+diff -b -w ${srcdir}/ref_tst_diskless3_create.cdl tst_diskless3_mmap_create.cdl
...
-diff ${srcdir}/ref_tst_diskless3_open.cdl tst_diskless3_mmap_open.cdl
+diff -b -w ${srcdir}/ref_tst_diskless3_open.cdl tst_diskless3_mmap_open.cdl
```

Verified locally against both checkout styles, so the fix does not simply trade
one line-ending assumption for the other:

| reference CDL | before | after |
| --- | --- | --- |
| LF (CI, `autocrlf=false`) | fails, `1,32c1,32` | **passes** |
| CRLF (dev box, `autocrlf=true`) | passes | **passes** |

`ctest -R "nc_test_run_mmap|nc_test_run_diskless"` is 3/3.

Merged to the fork's `main` as
[`76c1fcad1`](https://github.com/hyoklee/netcdf-c/commit/76c1fcad120ac1f74554ec0f5d19debafd62bed6),
which is the ref the workflow builds, so the next run picks it up with no
workflow change.

[Run #21](https://github.com/hyoklee/actions/actions/runs/33657246298) confirms
it: **215 of 215 in all three variants**, the first fully green Windows run of
this suite.

| variant | tests | passed | failed | wall clock |
| --- | ---: | ---: | ---: | ---: |
| `baseline` | 215 | 215 | 0 | 2m01s |
| `clio_vfd` | 215 | 215 | 0 | 2m59s |
| `clio_vol` | 215 | 215 | 0 | 3m26s |

The run was dispatched without `force`, so the `check` job's change detection
had to notice netCDF-C `main` moving to `76c1fcad1` on its own. It did.

### Worth knowing

* **Not an mmap defect.** The previous round's
  [`libsrc: mmap support on Windows`](https://github.com/hyoklee/netcdf-c/commit/e43aabc2d)
  commit is doing its job — this test only ever ran on Windows because of that
  work, and the file it produces is correct. The failure is downstream of it, in
  the comparison.
* **`-b -w` does hide real whitespace changes.** In CDL that means whitespace
  inside quoted attribute values. Every other netCDF-C test script has accepted
  that trade for years; matching them is better than inventing a third
  convention here.
* **One latent case is left alone.** `unit_test/run_auxmisc.sh:26` has the same
  shape — a `$srcdir` reference compared to generated output with bare `diff`.
  It passes today, so it stays out of the patch; recorded here in case its
  generator changes.

## Two more, from netCDF-C's own Windows CI

The CLIO suite is not the only Windows job in play. netCDF-C's own
`NetCDF-C CMake CI - Windows` — a wider build, 235 tests, with NCZarr, DAP and
the plugin machinery the CLIO suite leaves out — was failing two tests on the
fork. Both are older than any of the work above: the run *before* the mmap PR
failed on exactly the same two.

Worth recording for one reason beyond the fixes themselves: **neither
reproduces on a developer Windows box**, and in both cases the reason is the
same shape — the machine, the compiler and the netCDF build are irrelevant, and
what differs is a tool *around* the test.

### 12. `unit_test_run_dfaltpluginpath` compares against a mangled expectation

```
** compare: /C/Users/runneradmin/tmp/hdf5/lib/plugin;/C/ProgramData/hdf5/lib/plugin
         :: C;/Users/runneradmin/tmp/hdf5/lib/plugin;C;/ProgramData/hdf5/lib/plugin == no
```

Read the right-hand side. `C;` where `C:` belongs — a drive letter whose colon
has become a path separator. The left-hand side, which is what the library
actually returned, is correct. Only the *expectation* is broken.

`unit_test/run_dfaltpluginpath.sh` opens with:

```sh
if test "x$FP_MSVC" = x && test "x$FP_ISMINGW" = x ; then
FEATURE_PLUGIN_SEARCH_PATH=`echon "${FEATURE_PLUGIN_SEARCH_PATH}" | tr ':' ';'`
fi
```

Normalising `:` to `;` is right for a Unix-shaped default and wrong on Windows,
where the value already uses `;` and its only colons are drive letters. The
guard meant to skip it there reads `FP_MSVC` — **a variable that does not
exist**. `test_common.sh` exports `FP_ISMSVC` (`test_common.in:21`). So the
guard is always true, `tr` always runs, and

```
C:/Users/x/tmp/hdf5/lib/plugin;C:/ProgramData/hdf5/lib/plugin
```

becomes the `C;/Users/...` above.

Reproduced with `ncpathcvt` from a Windows build, feeding it the failing job's
own values — the broken guard returns the CI text character for character, the
fixed guard makes both sides equal.

Three more names of the same family turned up and were **deliberately left
alone**: `FP_MINGW` at `test_common.in:198` and `FP_MINGW`/`FP_MSYS` at `:210`,
which only a MinGW or MSYS build could confirm, and `$ISMSVC`/`$ISMINGW` at
`run_dfaltpluginpath.sh:27,47`, whose accidental effect is to compare in Unix
form on Windows — which happens to be a correct comparison, because both sides
go through `ncpathcvt -u`. Fixing what is not broken on a platform you cannot
test is how the next failure gets written.

### 13. `ncdump_test_unicode_directory`: MSYS rewrites the path before `ncgen` sees it

```
Creating Unicode String Directory 海
*** Generating netcdf-3 binary file 海/tst_utf.nc...
ncgen: Invalid argument
	(ncgen/genbin.c:genbin_netcdf:61)
```

`genbin.c:61` is `nc_create()`. The obvious reading — that
[defect 7](#7-ncgen-cannot-create-a-file-the-ansi-code-page-cannot-spell)'s UTF-8
manifest had not taken — is wrong, and the log says so if you look one line
further: `ncdump_test_unicode_path`, which puts the *same* character in the file
name rather than a directory, **passed** in the same run. Under `set -e` that
can only happen if the character reached `nc_create()` intact. The manifest
works.

Seven `ncgen` calls on the runner, one axis at a time, found the real shape:

| path | result |
| --- | --- |
| `tst_probeA_海.nc` — unicode leaf, no separator | ok |
| `probedir/tst_probeB.nc` — ASCII dir, forward slash | ok |
| **`海/tst_probeC.nc` — unicode dir, forward slash** | **FAILED** |
| `海\tst_probeD.nc` — same, backslash | ok |
| `D:/a/…/海/tst_probeE.nc` — absolute | ok |
| `./海/tst_probeF.nc` — `./` prefix | ok |
| `probedir/tst_probeG_海.nc` — ASCII dir + unicode leaf | ok |

Only one combination fails: relative, forward slash, non-ASCII first component.
Dumping the raw argv bytes a native executable receives says why:

```
passed:   海/tst.nc
received: 海C:/Users/runneradmin/micromamba/envs/CI/Library/tst.nc
```

Git-Bash translates POSIX paths in the argv of a native (non-MSYS) program.
Handed a relative path whose first component is not ASCII, it mistakes the
remainder for an *absolute* path and expands it against the MSYS root — here,
micromamba's `Library` directory — leaving `海` stuck on the front. That is not
a file name any OS accepts.

Three facts put this upstream of netCDF, and the first is the one that settles
it:

* **The backslash spelling passes.** `parsepath()` in `libdispatch/dpathmgr.c`
  rewrites every backslash to a forward slash as the first thing it does, so
  netCDF cannot tell `海\x` from `海/x`. One works and one does not, so
  whatever distinguishes them happened before `ncgen` started.
* `MSYS2_ARG_CONV_EXCL='*'` makes the original spelling arrive with its bytes
  intact and succeed.
* Locale is not involved. `LC_ALL=en_US.UTF-8` and `C.UTF-8` both still mangle
  it, and `locale charmap` already reported UTF-8. (This killed an attractive
  hypothesis: `test_common.sh` sets `LC_ALL="en_US.utf8"`, the glibc spelling,
  and it would have been satisfying to blame that. It is not the cause.)

The fix is a leading `./`, which marks the argument unambiguously relative.
`MSYS2_ARG_CONV_EXCL` was the alternative and is worse: per-invocation, and set
broadly it disables the conversion `${srcdir}` depends on in an autotools build,
where srcdir is a POSIX path a native `ncgen` cannot open — a failure
reproducible locally, which is how it was ruled out rather than guessed at.

**Why a developer box never sees it:** MSYS version. The runner is 3.6.10; the
Git for Windows that passes is 3.3.6. Same code page, same manifest, same
compiler — different `bash`.

### Both confirmed

Each fix was first verified on its own branch, which left the job red either
way — the two live in different files and neither PR carried the other. With
both merged, [run 33661856347](https://github.com/hyoklee/netcdf-c/actions/runs/33661856347)
on `main` is **235 of 235**:

```
 39/235 Test  #40: ncdump_test_unicode_directory ..... Passed  0.74 sec
200/235 Test #207: unit_test_run_dfaltpluginpath ..... Passed  0.61 sec
234/235 Test  #68: nc_test_run_mmap ................. Passed  0.74 sec
100% tests passed out of 235
```

`nc_test_run_mmap` passing here is worth noting separately: this is a wider
build than the CLIO suite, so [the CRLF fix](#the-last-failure-nc_test_run_mmap)
is confirmed in a second, independent configuration.

Both Windows jobs are now green — this one at 235/235, the CLIO suite at
215/215.

## Issues and pull requests

| defect | issue | pull request |
| --- | --- | --- |
| netCDF-C: `nc_perf` does not build with MSVC | Unidata/netcdf-c#3445 — *deleted upstream* | [Unidata/netcdf-c#3446](https://github.com/Unidata/netcdf-c/pull/3446) — **closed 2026-08-30 by WardF without merging or comment**; carried on the fork's `main` instead |
| clio-core: Windows shm fully committed against the paging file | [iowarp/clio-core#1061](https://github.com/iowarp/clio-core/issues/1061) | [#1063](https://github.com/iowarp/clio-core/pull/1063) |
| clio-core: shm failures reported with `strerror(errno)` | [iowarp/clio-core#1062](https://github.com/iowarp/clio-core/issues/1062) | [#1063](https://github.com/iowarp/clio-core/pull/1063) |
| clio-core: client aborts in ZeroMQ `epoll_ctl` with `EBADF` | [iowarp/clio-core#1064](https://github.com/iowarp/clio-core/issues/1064) | *open — not root-caused* |
| clio-core: the runtime's client pool never releases a connection | [iowarp/clio-core#1065](https://github.com/iowarp/clio-core/issues/1065) | *open — needs a lifetime change first* |
| HDF5: `H5Pget_driver_info()` pushes an error on a documented normal return | [HDFGroup/hdf5#6651](https://github.com/HDFGroup/hdf5/issues/6651) | [#6652](https://github.com/HDFGroup/hdf5/pull/6652) |
| netCDF-C: Windows registers 204 of the 215 tests Linux and macOS run | [hyoklee/netcdf-c#2](https://github.com/hyoklee/netcdf-c/issues/2) | [hyoklee/netcdf-c#1](https://github.com/hyoklee/netcdf-c/pull/1) (merged to the fork's main) and upstream [Unidata/netcdf-c#3449](https://github.com/Unidata/netcdf-c/pull/3449) — **closed 2026-09-01 by WardF without merging or comment** |
| netCDF-C: `nc_test_run_mmap` diffs CRLF `ncdump` output against an LF reference | [hyoklee/netcdf-c#3](https://github.com/hyoklee/netcdf-c/issues/3) | [hyoklee/netcdf-c#4](https://github.com/hyoklee/netcdf-c/pull/4) (merged to the fork's main as `76c1fcad1`) |
| netCDF-C: `run_dfaltpluginpath.sh` guards on `FP_MSVC`, which is never defined | [hyoklee/netcdf-c#5](https://github.com/hyoklee/netcdf-c/issues/5) | [hyoklee/netcdf-c#6](https://github.com/hyoklee/netcdf-c/pull/6) (merged to the fork's main as `e0c939c8c`) |
| netCDF-C: MSYS rewrites a relative unicode directory in `ncgen`'s argv | [hyoklee/netcdf-c#7](https://github.com/hyoklee/netcdf-c/issues/7) | [hyoklee/netcdf-c#8](https://github.com/hyoklee/netcdf-c/pull/8) (merged to the fork's main as `43372b48c`) |

Branches on the forks:
[`hyoklee/netcdf-c:fix/nc-perf-msvc-portability`](https://github.com/hyoklee/netcdf-c/tree/fix/nc-perf-msvc-portability),
[`hyoklee/netcdf-c:fix/windows-test-parity`](https://github.com/hyoklee/netcdf-c/tree/fix/windows-test-parity),
[`hyoklee/netcdf-c:fix/windows-test-parity-upstream`](https://github.com/hyoklee/netcdf-c/tree/fix/windows-test-parity-upstream) (the ten commits rebased onto Unidata `main`, for #3449; kept current even though the PR is closed),
[`hyoklee/netcdf-c:fix/win-run-mmap-crlf`](https://github.com/hyoklee/netcdf-c/tree/fix/win-run-mmap-crlf),
[`hyoklee/netcdf-c:fix/win-dfaltpluginpath-fp-ismsvc`](https://github.com/hyoklee/netcdf-c/tree/fix/win-dfaltpluginpath-fp-ismsvc),
[`hyoklee/netcdf-c:fix/win-unicode-dir-msys-argconv`](https://github.com/hyoklee/netcdf-c/tree/fix/win-unicode-dir-msys-argconv),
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
