The 65Org16 is a CPU core very closely related to the familiar 6502
  - 32-bit address space
    - by using 16-bit bytes
  - with no specific support for 8-bit bytes
  - with BCD mode as unspecified behaviour
  - and otherwise all opcodes and addressing modes like NMOS 6502

The idea is to get to a 32-bit address space with the least possible work, and the least possible debate about all the possible ways to enhance 6502, which always lead to a big discussion.

This project, in a branch of the verilog-6502, is based on a particular implementation of the 6502. But other implementations could be used as a basis.

Once we have a working 65Org16, we can take further branches, or forks, and pursue particular ideas about adding to the 6502 architecture.

Any variant will surely need at least an assembler, and possibly a monitor, a disassembler, and so on. At least one high level language would be nice.