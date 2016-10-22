The 65Org16 is a CPU core very closely related to the familiar 6502:

* with 32-bit address space (by using 16-bit bytes)
* with no specific support for 8-bit bytes
* with BCD mode not supported
* and otherwise all opcodes and addressing modes are like the NMOS 6502
* sign bit is bit 15, overflow bit is bit 14

(The idea is to get to a 32-bit address space with the least effort, and the least debate about all the possible ways to enhance 6502, which always leads to a big discussion but usually with no concrete outcome.)

This project, now seen working on FPGA, is based on Arlet Ottens' implementation of the 6502 - but other implementations could be used as a basis. [Here's an index of forum discussions](http://forum.6502.org/viewtopic.php?t=1982) about it.

* there are two assemblers
* there are two emulators (with mini-assemblers)

See below for details.

From a 65Org16 base, we can take further branches, or forks, and pursue particular ideas about adding to the 6502 architecture.

The original fork and branch stays close to the NMOS 6502: other forks will extend, modify or reduce the instruction set or the architecture.

* [ElEctric_EyE's fork](https://github.com/ElEctric-EyE/verilog-6502) ([discussion thread](http://forum.6502.org/viewtopic.php?t=1842)) will add registers and discard BCD mode and the SED and CLD instruction.

Any variant will surely need at least an assembler, and possibly a monitor, a disassembler, and so on. At least one high level language would be nice.

* There's a [fork of Mike Naberezny's py65 emulator](https://github.com/BigEd/py65) which models the 65Org16 and includes a primitive assembler and disassembler
* There's an [in-browser emulator] (http://biged.github.com/6502js/) forked from Nick Morgan's easy6502, which also emulates the 65Org32

* Anton Treuenfels's [HXA assembler](http://home.earthlink.net/~hxa/) family [supports the 65Org16](http://home.earthlink.net/~hxa/docs/hxa_demo.htm#l12)
* [Andrew John Jacob's](http://www.obelisk.demon.co.uk/) dev65 assembler has an [experimental pre-release](http://forum.6502.org/viewtopic.php?p=15144#15144) which supports the 65Org16

The core name is a tribute to Mike Naberezny's [6502.org](http://6502.org) site. [Here's the original announcement thread](http://forum.6502.org/viewtopic.php?t=1824).

Other active projects seeking to extend the 6502 architecture include

* André Fachat's [65k](http://www.6502.org/users/andre/65k/index.html) ([announcement thread](http://forum.6502.org/viewtopic.php?t=1671))
* Ruud Baltissen's [RB6502](http://www.baltissen.org/newhtm/rb6502.htm) ([announcement thread](http://forum.6502.org/viewtopic.php?t=1675))
