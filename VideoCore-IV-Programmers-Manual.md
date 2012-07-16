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

No copyrighted materials are contained in this repository.
</pre>
Contributors:
* Phire
* Matt
* Booto
* Herman
* David

## Notes
1. NOTE: This is in a very early state and is of limited accuracy.  This is an early release by request.
2. Mnemonics wont match official VideoCore IV due to this being an independent work.  That said we have tried to match up names with the existing names in the Alphamosaic and Broadcom patents.
3. Not all instructions have been tested at this stage.
4. Mnemonics have been aligned vaguely with ARM, AVR given the expected audience (Raspberry Pi users).  They are subject to change.
5. Vector instructions to come soon.

## Programmer's Model

### Data Formats

### Register Configuration
General purpose 32-bit registers:
- r0, r1, ..., r15.

Special purpose 32-bit registers:
- sp or r25 the stack pointer.
- lr or r26 the link register for saving return address on execution of branch-and-link instructions.
- sr or r30 the processor status register (---- ---- ---- ---- ---- ---- ---- ZNCV).
- pc or r31 the program counter holding the current execution address.

The program counter can't be accessed directly, due to pipeline restrictions. Trying to access will cause a crash, but the push/pop will safely skip over it.

## Instructions

### Instruction Formats
<pre>
1111 1xxx xxxx xxxx yyyy yyyy yyyy yyyy yyyy yyyy yyyy yyyy yyyy vvvv vvvv vvvv vvvv vvvv vvvv vvvv vvvv  vector80
1111 0xxx xxxx xxxx yyyy yyyy yyyy yyyy yyyy yyyy yyyy yyyy yyyy                                          vector48
1110 xxxx xxxx xxxx yyyy yyyy yyyy yyyy yyyy yyyy yyyy yyyy yyyy                                          scalar48
10xx xxxx xxxx xxxx yyyy yyyy yyyy yyyy                                                                   scalar32
0xxx xxxx xxxx xxxx                                                                                       scalar16
</pre>

### Condition Codes
<pre>
Bits    Comment     Meaning        Name 
0000    Simple      Equal          eq
0001    Simple      Not Equal      ne
0010    Unsigned    C set, &lt;       cs/lo    Note inverted sense of carry from ARM.
0011    Unsigned    C clear, &gt;=    cc/hs    Note inverted sense of carry from ARM.
0100    Simple      N set          mi
0101    Simple      N clear        pl
0110    Simple      V set          vs
0111    Simple      V clear        vc
1000    Unsigned    &gt;              hi 
1001    Unsigned    &lt;=             ls
1010    Signed      &gt;=             ge
1011    Signed      &lt;              lt
1100    Signed      &gt;              gt
1101    Signed      &lt;=             le 
1110    Simple      Always 
1111    Simple      Never          f
</pre>

### Scalar 16 Bit Instruction Word
<pre>
0000 0000 0000 0001    nop                 No operation

0000 0000 010d dddd    b rd                Branch to address in rd, ie. pc = rd.
0000 0000 011d dddd    bl rd               Save pc to lr and branch to target, ie. pc = rd.

0000 0000 1000 dddd    tbb rd              Table branch byte.  pc = pc + *(s8 *)(pc+rd)
0000 0000 1010 dddd    tbs rd              Table branch short. pc = pc + *(s16 *)(pc+rd)    
</pre>

Memory Operations:
<pre>
0000 0010 0bbm mmmm    pop    rb-rm         Pop registers from stack (highest first).
0000 0010 1bbm mmmm    push   rb-rm         Push registers to stack (lowest first).
0000 0011 0bbm mmmm    popl   rb-rm         Pop registers from stack and final value into pc.
0000 0011 1bbm mmmm    pushl  rb-rm         Push lr followed by registers onto stack.

                                            where: 
                                            - rb is r0, r6, r16, or r24 for bb == 00, 01, 10, 11.
                                            - rm = (rb+m+1)&31

0000 010o oooo dddd    ld   rd, o*4(sp)      Load from memory relative to stack pointer.
0000 011o oooo dddd    st   rd, o*4(sp)      Store to memory relative to stack pointer.

0000 1000 ssss dddd    ld   rd, (rs)         Load u32 from memory.
0000 1001 ssss dddd    st   rd, (rs)         Store u32 to memory.
0000 1010 ssss dddd    lds  rd, (rs)         Load u16 from memory.
0000 1011 ssss dddd    sts  rd, (rs)         Store u16 to memory.
0000 1100 ssss dddd    ldb  rd, (rs)         Load u8 from memory.
0000 1101 ssss dddd    stb  rd, (rs)         Store u8 to memory.

0001 0ooo oood dddd    lea  rd, o*4(sp)      rd = sp + o*4

0001 1ccc cooo oooo    b&lt;cc&gt;  $+o*2          Branch on condition to target.

0010 uuuu ssss dddd    ld  rd, u*4(rs)       rd = *(rs + u*4)
0011 uuuu ssss dddd    st  rd, u*4(rs)       *(rs + u*4) = rd

</pre>
Arithmetic and Logical Operations:
<pre>
010 op:5 s:4 d:4     Rd = Rd op Ra        Register with Register logical and arithmetic operations.
011 op:4 u:5 d:4     Rd = Rd op #uuuuu    Register with Immediate logical and arithmetic operations.
</pre>
Where op is (use 0 for lsb if a 4 bit operation field):
<pre>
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
11010    lsr    rd, ra        rd = rd &gt;&gt; ra                   Logical shift right.
11011    clz    rd, ra        rd = count_leading_zeros(ra)    Count leading zeros.
11100    lsl    rd, ra        rd = rd &lt;&lt; ra                   Logical shift left.
11101    brev   rd, ra        rd = reverse(ra) &gt;&gt; (32-ra)     Reverse bits and shift right.
11110    asr    rd, ra        rd = rd &gt;&gt;&gt; ra                  Arithmetic shift right.
11111    abs    rd, ra        rd = abs(ra)                    Absolute value.

Where:
  All bit shifts counts are modulo 32 (ie. masked with &31).
  bit(x) =  1 &lt;&lt; x
  mask(x) = bit(x)-1

</pre>
  
### Scalar 32 Bit Instruction Word
Branch conditionally on the comparison of two registers or a register and immediate:
<pre>
1000 cccc 0000 dddd 01ss ssoo oooo oooo    b&lt;cc&gt; rd, rs, $+o*2                if (rd &lt;cc&gt; rs) then branch
1000 cccc 0000 dddd 11uu uuuu oooo oooo    b&lt;cc&gt; rd, #%i, $+o*2               if (rd &lt;cc&gt; i) then branch
</pre>

Add a increment then branch conditionally based on a comparison:
<pre>
1000 cccc aaaa dddd 00ss ssoo oooo oooo    addcmpb&lt;cc&gt; rd, ra, rs, {$+o*2}    rd += ra; if (rd &lt;cc&gt; rs) then branch
1000 cccc iiii dddd 01ss ssoo oooo oooo    addcmpb&lt;cc&gt; rd, #i, rs, {$+o*2}    rd += i;  if (rd &lt;cc&gt; rs) then branch
1000 cccc aaaa dddd 10uu uuuu oooo oooo    addcmpb&lt;cc&gt; rd, ra, #u, {$+o*2}    rd += ra; if (rd &lt;cc&gt; u) then branch
1000 cccc iiii dddd 11uu uuuu oooo oooo    addcmpb&lt;cc&gt; rd, #i, #u, {$+o*2}    rd += i;  if (rd &lt;cc&gt; u) then branch
</pre>

Long conditional branch and branch and link:
<pre>
1001 cccc 0ooo oooo oooo oooo oooo oooo    b&lt;cc&gt; {$+o*2}                      if (&lt;cc&gt;) then branch to target.
1001 oooo 1ooo oooo oooo oooo oooo oooo    bl {$+o*2}                         Save pc to lr and branch to target.
</pre>

Memory access:
<pre>
# Conditional Ld/St with (ra, rb)
1010 0000 ww0d dddd aaaa accc c00b bbbb                           "; ld%s{w}%s{c} r%i{d}, (r%i{a}, r%i{b})"
1010 0000 ww1d dddd aaaa accc c00b bbbb                           "; st%s{w}%s{c} r%i{d}, (r%i{a}, r%i{b})"
1010 0000 ww0d dddd aaaa accc c10u uuuu                           "; ld%s{w}%s{c} r%i{d}, 0x%x{u}(r%i{a})"
1010 0000 ww1d dddd aaaa accc c10u uuuu                           "; st%s{w}%s{c} r%i{d}, 0x%x{u}(r%i{a})"
1010 0000 wwxd dddd aaaa accc cxxu uuuu                           "; bad ld/st with (ra, rb) or (ra, #u)"

# Conditional Ld/St with Post increment
1010 0101 ww0d dddd ssss sccc c000 0000                           "; ld%s{w}%s{c} r%i{d}, (r%i{s})++"
1010 0101 ww1d dddd ssss sccc c000 0000                           "; st%s{w}%s{c} r%i{d}, (r%i{s})++" 
1010 0101 wwxd dddd ssss sccc cxxx xxxx                           "; bad ld/st with post increment addressing";

# Non conditional
1010 0010 ww0d dddd ssss suuu uuuu uuuu                           "; ld%s{w} r%i{d}, 0x%x{u}(r%i{s})"
1010 0010 ww1d dddd ssss suuu uuuu uuuu                           "; st%s{w} r%i{d}, 0x%x{u}(r%i{s})"
1010 0011 ww0d dddd ssss siii iiii iiii                           "; guess ld%s{w} r%i{d}, 0x%x{i}(r%i{s})"
1010 0011 ww1d dddd ssss siii iiii iiii                           "; guess st%s{w} r%i{d}, 0x%x{i}(r%i{s})""

1010 0x1y ww0d dddd ssss siii iiii iiii                           "; ld%s{w} r%i{d}, 0x%x{u}(r%i{s}) x=%d{x}, y=%d{y}"
1010 0x1y ww1d dddd ssss siii iiii iiii                           "; st%s{w} r%i{d}, 0x%x{u}(r%i{s}) x=%d{x}, y=%d{y}"

# 1010 10.. Ld/st with 16 bit offset
1010 1001 ww0d dddd oooo oooo oooo oooo                           "; ld%s{w} r%i{d}, 0x%0x{o}(sp)"
1010 1001 ww1d dddd oooo oooo oooo oooo                           "; st%s{w} r%i{d}, 0x%0x{o}(sp)"
1010 1011 ww0d dddd oooo oooo oooo oooo                           "; ld%s{w} r%i{d}, 0x%x{o}(r0)"
1010 1011 ww1d dddd oooo oooo oooo oooo                           "; st%s{w} r%i{d}, 0x%x{o}(r0)"

1010 1xxx ww0d dddd oooo oooo oooo oooo                           "; ld%s{w} r%i{d}, 0x%x{o}(?? %i{x})"
1010 1xxx ww1d dddd oooo oooo oooo oooo                           "; st%s{w} r%i{d}, 0x%x{o}(?? %i{x})"
</pre>

<pre>
1100 0100 100d dddd aaaa accc c00b bbbb                           "; divs r%i{d}, r%i{a}, r%i{b}"
1100 0100 111d dddd aaaa accc c00b bbbb                           "; divu r%i{d}, r%i{a}, r%i{b}"
1100 0100 100d dddd aaaa accc c10u uuuu                           "; divs r%i{d}, r%i{a}, #%d{u}"
1100 0100 111d dddd aaaa accc c10u uuuu                           "; divu r%i{d}, r%i{a}, #%d{u}"
</pre>

<pre>
1100 0101 111d dddd aaaa accc c00b bbbb                           "; add%s{c} r%d{d}, r%d{a}, r%d{b} shl 8"
</pre>
Conditional Arithmetic and Logical Operations:
<pre>
1100 00 op:5 d:5 a:5 c:4 00 b:5          &lt;op&gt;&lt;cc&gt; rd, ra, rb                  if (&lt;cc&gt;) then rd = rd op ra
1100 00 op:5 d:5 a:5 c:4 10 u:5          &lt;op&gt;&lt;cc&gt; rd, ra, #u                  if (&lt;cc&gt;) then rd = ra op u

Where:
  op is an operation is according to 5 bit operation table (see 16 bit instructions):
    mov, cmn, add, bic, mul, eor, sub, and, mvn, ror, cmp, rsb, btst, or, extu, max,
    bset, min, bclr, adds2, bchg, adds4, adds8, adds16, exts, neg, lsr, clz, lsl, brev, asr, abs

  cc is a condition code test (see condition code table):
    eq,ne ,cs/lo, cc/hs, mi, pl, vs, vc, hi, ls, ge, lt, gt, le 

</pre>
### Scalar 48 Bit Instruction Word
Memory access:
<pre>
1110 0101 000 d:5 o:32                     lea rd, o(pc)                      rd = pc + o

1110 0110 00 0 d:5 s:5 o:27                ld  rd, o(rs)                      Load u32 from address rs+o to rd+o
1110 0110 00 1 d:5 s:5 o:27                st  rd, o(rs)                      Store u32 from rd to address rs+o
1110 0110 01 0 d:5 s:5 o:27                lds rd, o(rs)                      Load u16 from address rs+o to rd
1110 0110 01 1 d:5 s:5 o:27                sts rd, o(rs)                      Store u16 from rd to address rs+o
1110 0110 10 0 d:5 s:5 o:27                ldb rd, o(rs)                      Load u8 from address rs+o to rd+o
1110 0110 10 1 d:5 s:5 o:27                stb rd, o(rs)                      Store u8 from rd to address rs+o

1110 0111 00 0 11111 s:5 o:27              ld  rd, o(pc)                      Load u32 pc relative.
1110 0111 00 1 11111 s:5 o:27              st  rd, o(pc)                      Store u32 pc relative.
1110 0111 01 0 11111 s:5 o:27              lds rd, o(pc)                      Load u16 pc relative.
1110 0111 01 1 11111 s:5 o:27              sts rd, o(pc)                      Store u16 pc relative.
1110 0111 10 0 11111 s:5 o:27              ldb rd, o(pc)                      Load u8 pc relative.
1110 0111 10 1 11111 s:5 o:27              stb rd, o(pc)                      Store u8 pc relative.

</pre>
Arithmetic and Logical operations with 32 bit immediate:
<pre>
1110 10 p:5 d:5 u:32                       &lt;op&gt; rd, #u                        rd = rd op u
1110 11 s:5 d:5 u:32                       add rd, rs, #u                     rd = rs + u
</pre>

### Vector Instructions