# Odin Kernel

A freestanding x86-64 kernel written in [Odin](https://odin-lang.org/) and assembly. It boots with Limine, sets up the CPU's descriptor and interrupt tables, validates the bootloader's memory map, and initializes a physical page allocator.

## Boot in QEMU

On Linux, install Make, Odin, Clang, LLD, Limine, xorriso, and QEMU with `qemu-system-x86_64`. The Makefile expects Limine's boot files in `/usr/share/limine`. If your distribution puts them elsewhere, pass `LIMINE_DIR=/path/to/limine` to Make.

```sh
git clone https://github.com/nhlmg93/odin-kernel.git
cd odin-kernel
make run
```

QEMU runs without a graphical display and sends serial output to your terminal. A successful boot prints:

```text
Kernel initialized
```

The kernel then halts by design. There is no shell prompt. Press Ctrl+C to stop QEMU.

## Build and test

| Command | Purpose |
| --- | --- |
| `make build` | Link the kernel at `build/kernal.elf`. |
| `make iso` | Create the bootable image at `build/kernal.iso`. |
| `make check` | Type-check the freestanding target. |
| `make test` | Run the Odin tests on the host. |
| `make boot-test` | Boot a test image in QEMU and check the exit status and serial output. |
| `make verify` | Run the type check, host tests, and boot test in sequence. |

The [boot test](scripts/boot-test.sh) requires Bash and GNU `timeout`. It allows ten seconds for QEMU to exit and looks for `BOOT TEST PASSED` in `build/kernal-boot-test.log`.

Start with [main.odin](main.odin) for the initialization sequence and [allocator.odin](allocator.odin) for physical page management.
