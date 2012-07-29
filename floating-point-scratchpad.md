1100 1000 1000 0000 0011 1111 0100 0000


The floating point instructions seem to follow the same instruction format as the other 32bit logic/arithmetic instructions but with a prefix of `1100 1xxx` or `c8`

    1100 10 op:5 d:5 a:5 c:4 00 b:5      opf Rd, Ra, Rb
    1100 10 op:5 d:5 a:5 c:4 10 u:5      opf Rd, Ra, #u

The length of op is unknown (3-6 bits, probably 4) and its possible that 0 is the only immediate that makes sense for immediate versions.


