# Carry-less multiply (clmul, clmulh)
Also known as _binary polynomial multiplication_

## Applications

- CRC and CRC-like ("industry") algorithms
- Hashing, PRNG
- Gray decode
- *add additional applications here*

## Comments

The crypto extension will provide a vectorized clmul instruction. I think it would make sense for the "full" version of the B extension to include a scalar carry-less multiply.

~ Clifford

What bit widths are most useful for these instructions? 8, 16, 32, 64?
If we offer CRC32, does that change which widths are useful?

~ Ken