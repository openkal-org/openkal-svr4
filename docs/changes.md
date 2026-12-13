# openkal-svr4: what each version changed

Newest first, as the README kept them before it was shortened; the README states the current release.

## What 0.4.0 changes (openkal 0.27)

openkal 0.27 converges the surface (its `docs/model.md` is the model, `docs/migration/0.27.md` the
names), and this implementation follows it: what it provided behaves as before under the new names, and what is
new is stated here. `src/general.cpp` holds the
general operations: `kal_close` and `kal_stream_of` dispatch on a handle's kind, `kal_props` on an
interface's position, to the unit that implements each. What 0.26.3 added to `openkal.process` and this
implementation does not claim --- the terminal's foreground --- is refused with `kal_err_not_supported`. A file with no name (`KAL_OPEN_ANONYMOUS`) is a file made under `/tmp` and unlinked at once: these
systems have no anonymous memory object a handle can carry.

## What 0.3 adds: programs that start programs

`openkal.process` and `openkal.space` are claimed. A program starts another (`fork`,
`execve`, `wait`, `kill`: `kal_process_spawn` and its kin), waits for it, ends it, gives it
streams, a null device or a channel (a pipe), and starts a context in a copy of its space
(`kal_space_start`, on `fork`), over which a C library composes `fork` itself. So a shell or
a command interpreter built for this row starts external commands. What is known of a
program (`kal_process_info`) is its identifier, whether it has ended and its processor time
(`times`); its start and its memory are not, and `kal_process_open_id` is not claimed. A
start's resource preference reaches the program in `KAL_RESOURCES`, which
`kal_env_resources` reads.

The source had been written for 0.1 and kept: under the emulation the replacement of an
image left it (below), so a started program could not be observed. It is run now on the
System V kernel and under ibcs-us 4.3-2, where it stays. Three things it lacked were found
by the suite and added (a handle to the program itself and what is known of a program, the
channel, the preference), and one was corrected: the kernel's `wait` answers the status in
its second result, and ibcs-us does so only when it is also given a place for it, as a C
library's `wait(&status)` gives; the call now gives one.

## What 0.2 changes (openkal 0.26)

Nothing that a program built over this package observes: the manifest declares
`openkal = "^0.26.0"`. What 0.26 requires is of `openkal.process`, which this package
does not claim: a start bounded by the environment alone (clause 7.6) and a unit claimed
only where a reference can be made (clause 7.18). The arguments and the variables a
program receives are read from the vectors the kernel gave it, where they lie, so no
table bounds their number or their length.

The source kept for `openkal.process` (`src/unclaimed/process.cpp`, not built) is held to
the same clauses for the day it is claimed: it allocates both vectors of a start at their
measured size, it answers `kal_err_not_supported` from `kal_process_job_create` and does
not state `KAL_PROCESS_PROP_JOB_OBSERVE`, and the kernel's refusal of a start for its
size (`E2BIG`) is now `kal_err_no_space` in the translation every source shares
(`src/common.h`), where it was `kal_err_io`. None of this had been run in 0.2; from 0.3 the
source is `src/process.cpp`, built, run and claimed (above).

**`kal_env_var_at` answers a variable's name.** 0.1 answered the whole entry,
`NAME=value`, which `kal_env_var` does not find again; `openkal/env.h` states the name.
The specification's suite reported the enumeration as not observed, because the first
entry already failed, so the defect was read as an empty environment.
