# Bit fields (bfext, clri, maki, bfxp)

## Applications

- bit permutation
- protocol encode/decode
- *add additional applications here*

## Comments

`clri` is just an AND with a constant mask. If the mask is loaded from memory and the load is counted as one instruction, then `clri` replaces only two instructions. Otherwise it's up to three instructions if we add two instructions for `li`. (In many applications the mask may be loaded into a globally allocated register, so there may be only one AND instruction required in the hot path.) The encoding space needed for `clri` would be rather large because of the two immediates. So I think the case for `clri` is not very strong.

`maki` is equivalent to a left shift by XLEN-size followed by a (logical) right shift by XLEN-offset. Both can be implemented with compressed instructions if rs=rd, resulting in a fuse-able 32-bit sequence. The encoding space needed for `maki` would be rather large because of the two immediates. So I think the case for `maki` is also not very strong.

`bfxp` is an interesting idea but not a viable option for many implementations as it requires 48-bit opcodes. In summary: So far I haven't really seen a very convincing RISC-V proposal for bit fields.

~ Clifford

*add your comments here*