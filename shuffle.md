# Generalized Shuffle (shfl, unshfl, shfli, unshfli)

## Applications

- bit permutation
- LUT input permutations
- bitboards (e.g. for chess engines)
- *add additional domains here*

## Comments

I think that, similar to [grev/grevi](grev), some shfli/unshfli pseudo-ops should be included in the base bitmanip ISA, at least the `zip` instruction. More advanced implementations may opt to implement full generalized shuffle.

~ Clifford

*add your comments here*