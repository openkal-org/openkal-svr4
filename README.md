# openkal-svr4

An implementation of [openkal](https://github.com/openkal-org/openkal) for UNIX System V Release 4
and its descendants on i386, written on the kernel's own system-call interface. A program built
over it links no file of the system, neither its C library nor its headers: the C library is
[openkal-musl](https://github.com/openkal-org/openkal-musl), and the program is one static ELF32
executable.

The rows are [openkal-platform](https://github.com/openkal-org/openkal-platform)'s
(`i686-svr4-musl`), which states this package as the `kernel-abi` layer:

```toml
[[platform.provider]]
serves = ["i686-svr4-musl"]
layers = { "kernel-abi" = { name = "openkal-svr4", version = "0.4.0", features = ["standalone"] } }
```

| | |
|---|---|
| Release | 0.4.0, for openkal 0.27 |
| Interfaces | `abort`, `stream`, `memory`, `env`, `time`, `fs`, `terminal`, `process`, `space` |
| Absent | `task` (Release 4.0's kernel has no threads), `random`, `exec`, `timeout`, `map`, `region`, `net`, `datagram`, `prof`, `debug` |
| Run on | AT&T UNIX System V/386 Release 4.0 in QEMU, and under an emulation of the interface, both by CI |

## Documentation

- [Design notes](docs/design.md): what it is written on, the interfaces and their stated limits,
  where it was run and how to repeat it, the runner, the checks.
- [Changes](docs/changes.md): what each release added or changed.

## License

Apache-2.0.
