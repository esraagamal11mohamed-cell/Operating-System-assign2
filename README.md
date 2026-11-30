# Operating-System-assign2
This repository contains the C programs from Lab 5 (Process Management, Linker, and Loader), a `Makefile` to build and run all examples, written explanations in `answers.txt`, and an open-source license.

## Installation

These programs target a Linux/POSIX environment (for `<unistd.h>`, `fork()`, and `ldd`).

Make sure `gcc` and `make` are installed:

```bash
sudo apt update
sudo apt install gcc make
```

Clone the repository:

```bash
git clone https://github.com/esraagamal11mohamed-cell/Operating-System-assign2.git
cd Operating-System-assign2
```

## Usage

Build all executables using the `Makefile`:

```bash
make
```

Run each program individually:

```bash
./process_creation
./output_program
./simple_program
```

Or build and run all of them at once:

```bash
make run
```

Inspect dynamic library dependencies of `simple_program`:

```bash
ldd simple_program
```

Remove compiled binaries and object files:

```bash
make clean
```

## Project Structure

- `process_creation.c` — Demonstrates process creation using `fork()` and `getpid()`.
- `file1.c` & `file2.c` — Demonstrates compiling and linking multiple C source files.
- `simple_program.c` — Simple C program used to inspect dynamically loaded shared libraries with `ldd`.
- `Makefile` — Builds, runs, and cleans all example programs.
- `answers.txt` — Explanations of the Lab 5 code examples, the role of the Linker, and the role of the Loader.
- `screenshots/` — Screenshots of compiling and running the code.
- `LICENSE` — MIT License.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
