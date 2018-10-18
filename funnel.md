# Funnel shift (fsl, fsr)

## Applications

- mask generation
- bit/byte permutations on >XLEN blocks
- consuming a non-byte-aligned bit-stream of variable-length words
- *add additional applications here*

## Comments

Funnel shift inherently is a 3-argument operation. It can be emulated with the 4 instruction sequence `srl+neg+sll+or` and 2 spill registers. My gut-feeling is that it would be more important to support funnel shift instructions in vector context than in scalar context. However, if another bitmanip-related Z-extension adds 3-operand instructions (such as cmix), it might be worth considering to also include funnel shifts in that extension.

~ Clifford

*add your comments here*