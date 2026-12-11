# Quell

Quell is a small, statically typed language for writing quantum programs with classical control flow. The compiler takes a `.ql` file and turns it into a simple quantum assembly file (`.q`), and then a virtual machine runs that on a statevector simulator.

I wrote everything from scratch in C++17, including all the data structures, so the only outside library is GoogleTest for unit testing.

## Example

For a Bell pair, from `tests/data/bell.ql`:
```
func main() -> void {
  let q: qreg<2>;
  let c: breg<2>;

  H q[0];
  CNOT q[0] q[1];

  MEASURE q[0] c[0];
  MEASURE q[1] c[1];
}
```
which compiles to:
```
QUBITS 2
BITS 2

H 0
CNOT 0 1
MEASURE 0 0
MEASURE 1 1
```

## The language

- Functions look like `func name(a: int, b: int) -> int { ... }` with `return` and function calls, and every program starts at `main`.
- Types are `int`, `bool`, `qreg<n>` (a register of qubits), and `breg<n>` (a register of classical bits). Quell is very minimal right now, v2 will bring more types.
- Variables: `let x: int = 5;`
- `if (...) { ... } else { ... }` works with `==`, `!=`, `<`, `<=`, `>`, and `>=`, and the condition can read a measured bit, like `if (c[0] == 1)`.
- Gates: `H`, `X`, `Y`, `Z`, `S`, `T`, `CNOT`/`CX`, `CZ`, `SWAP`, `MEASURE`, and `RESET`.
- Rotations: `RX(n)`, `RY(n)`, `RZ(n)` and `PHASE(n)`, with an integer angle (yes yes I know not very practical, floats are coming)

## How it works

The lexer (`compiler/Lexer.cpp`) turns the source into tokens, and the parser (`compiler/Parser.cpp`) turns the tokens into an AST (`compiler/AST.hpp`). Then lowering (`compiler/Lower.cpp`) turns the AST into assembly, which means mapping the registers to actual qubit and bit indices and turning `if` statements and function calls into jumps and stack operations. After that, the emitter (`compiler/QEmitter.cpp`) writes out the `.q` file.

The VM (`backend/Backend.cpp`) reads the `.q` file, runs it for however many shots you ask for, and then gives the histogram of results and the final statevector.

The assembly has quantum instructions (`H 0`, `CNOT 0 1`, `MEASURE 0 0`, `INIT 0`) and classical ones (`MOVI`, `MOV`, `ADD`, `SUB`, `MUL`, `DIV`, `CMPEQ` and the other comparisons, `JMP`, `JZ`, `JNZ`, `PUSH`, `POP`, `CALL`, `RET`). The classical values live inside registers, letting measurement results control subsequent gates (as seen in teleportation).

## Building it

Requires CMake 3.16+ and a C++17 compiler. CMake downloads GoogleTest by itself.

```
cmake -S . -B build
cmake --build build
```

## Running it

```
./build/quell examples/bv/bv.ql --shots 1000 --seed 42
```

Options:

- `--shots N`: how many times to run
- `--seed N`: random seed for measurement
- `--emit-q out.q`: saves the compiled assembly
- `--hist out.txt`: saves the measurement histogram
- `--state out.txt`: saves the final statevector

## Examples

- `examples/bv/`: Bernstein-Vazirani, with the hidden string 101
- `examples/bb84/`: BB84 key distribution
- `examples/teleport/`: quantum teleportation, with the X and Z corrections picked from the measured bits

The `bv` and `bb84` folders have the `.ql` source, the compiled `.q` file, and an output file. The teleport one doesn't have a Quell source, it's written straight in assembly (because I wanted to see if I could and I did and I don't know why now).

## Tests

```
cd build
ctest
```

You can also just run `./build/run_tests`. The tests cover the data structures, the statevector and register code, the VM, and the compiler, which gets checked by comparing its output against the `.q` files in `tests/data/`.

## Layout

```
compiler/     lexer, parser, AST, lowering, emitter
backend/      virtual machine and instruction format
datastructs/  dynamic array, string, hash table, stack, complex, matrix, statevector, RNG
tools/        command-line program (quell_cli.cpp)
examples/     example programs
tests/        GoogleTest tests and test programs
```

## Known issues

- Rotation angles only support integers because floats don't work yet.
- `quell_formal_grammar.md` describes a bigger language (with generics and lambdas) to come in version 2.
- The teleport example is in assembly.

## License

Apache 2.0
