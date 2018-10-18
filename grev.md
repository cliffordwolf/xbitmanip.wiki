# Generalized Reverse (grev, grevi)

## Applications

- bit permutation
- endian-swapping (e.g. for big-endian)
- bit reversal (e.g. for FFT)
- bitboards (e.g. for chess engines)
- *add additional applications here*

## Comments

I think there is a strong argument for the inclusion of `brev` (`grevi rd,rs,-1`) and `bswap` (`grevi rd,rs,-8`) in a "base" bitmanip ISA. Furthermore I think that it makes sense reserve the full opcode space for grev/grevi so that implementations that implement more bitmanip functionality can provide brev/bswap simply via grevi.

~ Clifford

*add your comments here*