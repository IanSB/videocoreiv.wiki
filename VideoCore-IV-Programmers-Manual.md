# VideoCore IV Programmers Manual
<pre>
Disclaimer:

This is a independent documentation project based on a combination of static analysis and trial and error on
real hardware.  This work is 100% independent from and not sanctioned by or connected with Broadcom or its agents.
No Broadcom documents or materials were used beyond those publically available.

This work was undertaken and the information provided for non commercial use on the expectation that hobbyists of
all ages will find the details useful for understanding and working with their Raspberry Pi hardware.

The hope is that Broadcom will be flattered by the interest in the device and understand the benefits of opening up
understanding to a larger audience of potential customers and developers.

Broadcom should be commended with making their SoC available for a project as exciting as the Raspberry Pi.

No unauthorized materials are contained in this repository.
</pre>
Contributors:
* Phire
* Matt P
* Booto
* Herman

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
<pre>
000 
010 op:5 s:4 d:4  Register with Register logical and arithmetic operations.   Rd = Rd op Ra
011 op:4 u:5 d:4  Register with Immediate logical and arithmetic operations.  Rd = Rd op #uuuuu
</pre>
<pre>
   0000   0001   0010   0011   0100   0101   0110   0111   1000   1001   1010   1011   1100   1101   1110   1111
0  mov    add    mul    sub    mvn    cmp    btst   extu   bset   bclr   bchg   adds8  exts   lsr    lsl    asr
1  cmn    bic    eor    and    ror    rsb    or     max    min    adds2  adds4  adds16 neg    clz    brev   mla?

00000 mov
00001 cmn
00010 add
00011 bic
00100 mul
00101 eor
00110 sub
00111 and
01000 mvn
01001 ror
01010 cmp
01011 rsb
01100 btst
01101 or
01110 extu
01111 max
10000 bset
10001 min
10010 bclr
10011 adds2
10100 bchg
10101 adds4
10110 adds8
10111 adds16
11000 exts
11001 neg
11010 shr
11011 clz
11100 shl
11101 brev
11110 asr
11111 mla?

</pre>
  
### Scalar 32 Bit Instruction Word
### Scalar 48 Bit Instruction Word

### Vector Instructions

