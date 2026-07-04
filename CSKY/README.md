C-SKY Ghidra Processor Module
=============================

This module implements support for the C-SKY V1 (CK610) architecture in Ghidra.

Installation
------------
1. Copy the `CSKY` directory into your Ghidra installation's `Ghidra/Processors/` folder.
2. Restart Ghidra.
3. When importing an ELF file with machine ID 39 (MCORE), Ghidra should now recognize it as C-SKY CK610.

Features
--------
- Full disassembly for C-SKY V1 instruction set.
- Decompilation support (Sleigh semantics).
- ABI V1 calling conventions.
- DSP/MAC and FPU register support.

Files
-----
- `data/languages/cskyv1.ldefs`: Language definitions.
- `data/languages/cskyv1.pspec`: Processor specification.
- `data/languages/cskyv1.cspec`: Compiler specification.
- `data/languages/cskyv1.opinion`: ELF loading opinions.
- `data/languages/cskyv1.slaspec`: Sleigh top-level file.
- `data/languages/cskyv1.sinc`: Sleigh implementation file.
