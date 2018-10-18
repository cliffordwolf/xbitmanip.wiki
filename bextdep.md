# Bit Extract/Deposit (bext, bdep)

## Applications

- bit permutation
- find Nth set bit (aka "select")
- *add additional applications here*

## Comments

Similar instructions are available in x86 under the name pdep/pext. I have seen Cray MTA documents dating back as far as 2001 that mentions the `BIT_PACK` instruction, the equivalent of `bext` in Cray MTA/XMT. I'm all for including those two instructions, but not in the bitmanip "base" ISA as implementing single-cycle versions of bext/bdep is costly (but still much cheaper than for example a 4-cycle multiplier).

~ Clifford

*add your comments here*