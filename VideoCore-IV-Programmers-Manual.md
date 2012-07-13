# VideoCore IV Programmers Manual

## Programmer's Model

### Data Formats

### Register Configuration
General purpose 32-bit registers:
- r0, r1, ..., r15.

Special purpose 32-bit registers:
- sp or r25 the stack pointer.
- lr or r26 the link register for saving return address on execution of branch-and-link instructions.
- sr or r30 the processor status register (---- ---- ---- ---- ---- ---- ---- ZNCV).
- pc holding the current execution address.

## Instructions

### Instruction Formats
<pre>
1111 1xxx xxxx xxxx yyyy yyyy yyyy yyyy yyyy yyyy yyyy yyyy yyyy vvvv vvvv vvvv vvvv vvvv vvvv vvvv vvvv  vector80
1111 0xxx xxxx xxxx yyyy yyyy yyyy yyyy yyyy yyyy yyyy yyyy yyyy                                          vector48
1110 xxxx xxxx xxxx yyyy yyyy yyyy yyyy yyyy yyyy yyyy yyyy yyyy                                          scalar48
10xx xxxx xxxx xxxx yyyy yyyy yyyy yyyy                                                                   scalar32
0xxx xxxx xxxx xxxx                                                                                       scalar16
</pre>
### Scalar 16 Bit Instruction Word
### Scalar 32 Bit Instruction Word
### Scalar 48 Bit Instruction Word

### Vector Instructions


