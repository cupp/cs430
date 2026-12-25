# CS 430 (Computer Organization)

Course materials for CS 430 at Pepperdine University, Spring 2027.

The main text is Warford, [*Computer Systems*](https://computersystemsbook.com/), fifth edition, Chapters 10–12. PH is Patterson and Hennessy, *Computer Organization and Design, RISC-V Edition*, which is optional. The [RISC-V specification](https://docs.riscv.org/reference/isa/_attachments/riscv-unprivileged.pdf) is free. We number bits from the right, so bit 0 is the least significant.

The software is also free: [Digital](https://github.com/hneemann/Digital) for logic circuits, [Pepp](https://compsys-pep.com/) for Pep/9 microcode, [Venus](https://venus.cs61c.org/) for RISC-V assembly, and [Ripes](https://github.com/mortbopet/Ripes) for pipelines and caches.

## Lessons

Handouts are given out on paper in class. A PDF of each one is added after class with the solutions, and for a few lessons the slides.

| Lesson | Date | Topic | Reading | Materials |
|---|---|---|---|---|
| 1 | Mon Jan 11 | Below the ISA: levels, RTL and bit numbering | Warford pp. 577–580 | posted after class |
| 2 | Tue Jan 12 | Boolean algebra | Warford pp. 579–588 | posted after class |
| 3 | Thu Jan 14 | Logic diagrams and NAND; Digital lab | Warford pp. 585–597 | posted after class |
| 4 | Tue Jan 19 | Karnaugh maps | Warford pp. 597–607 | posted after class |
| 5 | Thu Jan 21 | Dual maps and don't-care conditions | Warford pp. 607–609 | posted after class |
| 6 | Mon Jan 25 | Multiplexers, decoders and adders | Warford pp. 609–617 | posted after class |
| 7 | Tue Jan 26 | The ALU | Warford pp. 617–626 | posted after class |
| 8 | Thu Jan 28 | Latches and flip-flops | Warford pp. 637–648 | posted after class |
| 9 | Mon Feb 1 | SR, JK, D and T flip-flops | Warford pp. 648–656 | posted after class |
| 10 | Tue Feb 2 | Sequential analysis | Warford pp. 657–662 | posted after class |
| 11 | Thu Feb 4 | Sequential design | Warford pp. 662–666 | posted after class |
| 12 | Mon Feb 8 | Registers, buses and memory chips | Warford pp. 666–674 | posted after class |
| 13 | Tue Feb 9 | Address decoding and the register bank | Warford pp. 674–682 | posted after class |
| 14 | Thu Feb 11 | The Pep/9 data section; Pepp lab | Warford pp. 692–700 | posted after class |
| 15 | Mon Feb 15 | The von Neumann cycle in microcode | Warford pp. 696–702 | posted after class |
| 16 | Tue Feb 16 | Bus protocols and stores | Warford pp. 703–707 | posted after class |
| 17 | Mon Feb 22 | Add, status bits and AndZ | Warford pp. 707–709 | posted after class |
| 18 | Tue Feb 23 | Indirect addressing and arithmetic shift right | Warford pp. 709–713 | posted after class |
| 19 | Thu Feb 25 | The control section | Warford pp. 713–716 | posted after class |
| 20 | Mon Mar 8 | The performance equation | Warford pp. 716–717, 738–739 | posted after class |
| 21 | Tue Mar 9 | RISC design principles and load/store machines | Warford pp. 739–741 | posted after class |
| 22 | Thu Mar 11 | Microcode in x86; data-bus width and alignment | Warford pp. 717–728, 742 | posted after class |
| 23 | Mon Mar 15 | The single-cycle datapath: fetch and R-type | Warford pp. 755–757; RISC-V spec, RV32I | posted after class |
| 24 | Tue Mar 16 | I-type, loads and the immediate generator | Warford pp. 757–760; RISC-V spec, RV32I | posted after class |
| 25 | Thu Mar 18 | Stores and branches | Warford pp. 759–760; RISC-V spec, RV32I | posted after class |
| 26 | Mon Mar 22 | `jal`, `jalr`, `lui` and `auipc` | RISC-V spec, RV32I | posted after class |
| 27 | Tue Mar 23 | The hardwired control unit | PH 4.4 (optional) | posted after class |
| 28 | Thu Mar 25 | The critical path; running programs on your CPU | PH 4.4 (optional) | posted after class |
| 29 | Tue Mar 30 | Pipelining: five stages | Warford pp. 760–764; RV32I note | posted after class |
| 30 | Thu Apr 1 | Data hazards and forwarding | Warford pp. 767–769; RV32I note | posted after class |
| 31 | Mon Apr 5 | Load-use hazards and stalls; Ripes | RV32I note | posted after class |
| 32 | Tue Apr 6 | Control hazards and branch prediction | Warford pp. 764–767; RV32I note | posted after class |
| 33 | Thu Apr 8 | Pipeline CPI; Ripes hazard lab | Warford pp. 765, 770 | posted after class |
| 34 | Mon Apr 12 | Superscalar execution and WAR hazards | Warford pp. 769–771; RV32I note | posted after class |
| 35 | Tue Apr 13 | Locality and direct-mapped caches | Warford pp. 729–738 | posted after class |
| 36 | Thu Apr 15 | Set-associative caches and replacement | Warford pp. 729–738 | posted after class |
| 37 | Mon Apr 19 | Write policies, miss types and access time | Warford pp. 729–738 | posted after class |
| 38 | Tue Apr 20 | Ripes cache lab: loop order and hit rates | none | posted after class |
| 39 | Thu Apr 22 | Multicore, the big picture and review | Warford pp. 771–774 | posted after class |

## Problem sets

| Problem set | Released | Due | Materials |
|---|---|---|---|
| 1. Combinational Circuits | Mon Jan 11 | Thu Jan 21 | posted on release |
| 2. Sequential Circuits and Memory | Thu Jan 28 | Thu Feb 11 | posted on release |
| 3. Pep/9 Microcode | Thu Feb 11 | Thu Feb 25 | posted on release |
| 4. Performance, RISC and CISC, and Bus Width | Mon Mar 8 | Thu Mar 18 | posted on release |
| 5. Datapath Traces and the Control-Signal Table | Tue Mar 16 | Tue Mar 30 | posted on release |
| 6. Pipelining and Hazards | Tue Mar 30 | Thu Apr 8 | posted on release |
| 7. Caches | Tue Apr 13 | Thu Apr 22 | posted on release |

## CPU project

| Milestone | Released | Due | Materials |
|---|---|---|---|
| 1. The ALU and the Register File | Tue Jan 26 | Thu Feb 11 | posted on release |
| 2. A Single-Cycle RV32I CPU | Mon Mar 15 | Thu Mar 25 | posted on release |
| 3. Branches, Jumps and a Computer Systems Program | Mon Mar 22 | Mon Apr 12 | posted on release |

## License

The handouts, notes, slides, solution sheets and problem statements are licensed under [CC BY-SA 4.0](LICENSE). The code and circuit files are licensed under the [MIT License](LICENSE-CODE).
