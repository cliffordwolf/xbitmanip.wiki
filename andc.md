# And-with-complement (andc)

## Applications

- MIX pattern
- applying masks
- And-inverter-graph evaluation
- SHA-3 (25x in each round, 24 rounds per block)
- *add additional applications here*

## Comments

It only replaces two instructions (`not` + `and`), but [preliminary experiments](http://svn.clifford.at/handicraft/2017/bitcode/notneg.txt) have shown that this is an extremely common sequence in bit manip code (much more common than any other not + binary-op combination). In most part this is because of the *Mix pattern* `and` + `andc` + `or`. I think there is a strong argument for including it in the "base" bitmanip ISA.

~ Clifford

*add your comments here*