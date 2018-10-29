# CRC (crc32[whb], crc32c[whb])

## Applications

- Calculating CRC32 and CRC32C
- *add additional applications here*

## Comments

Compared to clmul[h]-based approaches dedicated CRC instructions for the most widely-used CRC polynomials simplify code and provide a slight performance improvement. I think standardizing those instructions as separate Z-extension makes sense, but making them part of a standard "B" set doesn't make sense because imo the argument for a generic clmul[h] instruction is stronger, the overhead of clmul[h] is similar to the overhead of adding one of these CRC instructions, and requiring both for standard "B" would be overkill. (Despite my previous statements I now think there is no argument for reserving extra instructions for other polynomials.) On RV64, CRC with clmul[h] requires approx 1 instruction per byte, and approx. 0.3-0.5 instructions per byte with dedicated CRC instructions.

~ Clifford