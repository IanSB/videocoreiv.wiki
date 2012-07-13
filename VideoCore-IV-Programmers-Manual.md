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

00000    mov    rd, ra        rd = ra                         Move.
00001    cmn    rd, ra        ZNCV = cc(rd + ra)              Compare values by addition.
00010    add    rd, ra        rd = rd + ra                    Add
00011    bic    rd, ra        rd = rd & ~ra                   Logical bit clear.
00100    mul    rd, ra        rd = rd * ra                    Multiply.
00101    eor    rd, ra        rd = rd ^ ra                    Logical Exclusive Or.
00110    sub    rd, ra        rd = rd - ra                    Subtract.
00111    and    rd, ra        rd = rd & ra                    Logical And.
01000    mvn    rd, ra        rd = ~ra                        Not / 1s Complement.
01001    ror    rd, ra        rd = rotate_right(rd, ra)       Rotate right.
01010    cmp    rd, ra        ZNCV = cc(rd - ra)              Compare values.
01011    rsb    rd, ra        rd = ra - rd                    Reverse subtract.
01100    btst   rd, ra        Z = rd & bit(ra)                Bit test.
01101    or     rd, ra        rd = rd or ra                   Logical or.
01110    extu   rd, ra        rd = rd & mask(ra)              Mask left most bits.
01111    max    rd, ra        rd = max(ra, rd)                Maximum.
10000    bset   rd, ra        rd = rd & bit(ra)               Bit set.
10001    min    rd, ra        rd = min(ra, rd)                Minimum.
10010    bclr   rd, ra        rd = rd & ~bit(ra)              Bit clear.
10011    adds2  rd, ra        rd = rd + ra * 2                Add scaled by 2.
10100    bchg   rd, ra        rd = rd ^ bit(ra)               Bit change.
10101    adds4  rd, ra        rd = rd + ra * 4                Add scaled by 4.
10110    adds8  rd, ra        rd = rd + ra * 8                Add scaled by 8.
10111    adds16 rd, ra        rd = rd + ra * 16               Add scaled by 16.
11000    exts   rd, ra        rd = sign_extend(rd & mask(ra)) Mask left most bits and sign extend.
11001    neg    rd, ra        rd = -ra                        Negate.
11010    lsr    rd, ra        rd = rd lsr ra                  Logical shift right.
11011    clz    rd, ra        rd = count_leading_zeros(ra)    Count leading zeros.
11100    lsl    rd, ra        rd = rd lsl ra                  Logical shift left.
11101    brev   rd, ra        rd = reverse(ra) lsr (32-ra)    Reverse bits and shift right.
11110    asr    rd, ra        rd = rd asr ra                  Arithmetic shift right.
11111    mla?   r0, rd, ra    still to verify                 Multiply accumulate.

Where:
  All bit shifts counts are modulo 32 (ie. masked with &31).
  bit(x) =  1 shl x
  mask(x) = (1 shl x)-1

</pre>
  
### Scalar 32 Bit Instruction Word
### Scalar 48 Bit Instruction Word

### Vector Instructions

