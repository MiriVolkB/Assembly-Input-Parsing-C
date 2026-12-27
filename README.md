# Two-Pass Assembler in C

An assembler, written in C, that translates a simple 16-instruction assembly language into 14-bit machine code. It expands macros, builds a symbol table, resolves labels and reports errors by line.

Built by Miri Volk (Bookman) and Yocheved Weiser in 2023, as the final project of the Systems Programming Lab at The Open University of Israel.

## How it works

1. **Macros** (`pre_assembler.c`): replaces each macro call with its content and writes the expanded source to an `.am` file.
2. **First pass** (`first_pass.c`): checks every line, builds the symbol table and counts the instruction and data words. It keeps going after an error, so one run can show many errors.
3. **Second pass** (`second_pass.c`): fills in label addresses, encodes each instruction and writes the output files.

## Build and run

You need `gcc` and `make` on Linux.

```
make
./run examples/ex1
```

Leave out the `.as` ending. You can pass several files at once: `./run examples/ex1 examples/err`

## Output

| File | Contents |
| --- | --- |
| `.am` | Source code with the macros expanded |
| `.ob` | Machine code |
| `.ent` | Labels shared with other files (`.entry`), if there are any |
| `.ext` | Places that use labels from other files (`.extern`), if there are any |

**Known issue:** the `.ob`, `.ent` and `.ext` names lose the last three letters of the source name. For example, `program.as` gives `prog.ob`, and `examples/ex1.as` gives `examples/.ob`, which is a hidden file. Use `ls -a examples` to see it.

## Example

The first lines of code in `examples/ex1.as`:

```
MAIN: mov r3 ,LENGTH
LOOP: jmp L1(#-1,r6)
prn #-5
```

The start of the machine code for that file, where `.` is 0 and `/` is 1:

```
23   11
100  ........//./..
101  ....//........
102  ..../....././.
```

The first line gives the number of instruction words (23) and data words (11). After that, each line is an address and its 14-bit word.

## The language

| Kind | Words |
| --- | --- |
| Two operands | `mov` `cmp` `add` `sub` `lea` |
| One operand | `clr` `not` `inc` `dec` `red` `prn` |
| Jumps | `jmp` `bne` `jsr`, with optional parameters, such as `jmp L1(#-1,r6)` |
| No operands | `rts` `stop` |
| Directives | `.data` `.string` `.entry` `.extern` |
| Macros | Start with `mcr name` and end with `endmcr`. A call goes on a line of its own. |

## Examples

| File | Shows |
| --- | --- |
| `ex1.as` | A valid program |
| `err.as` | Many kinds of errors and their messages |
| `mac.as` | Macros used in the middle of a line, which are not supported and give errors |
| `empty_file.as` | A file with nothing but a blank line |
