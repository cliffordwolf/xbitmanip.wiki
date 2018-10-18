# Bit-matrix operations (bmatxor, bmator, bitmatflip)

## Usage domain

*add additional domains here*

## Comments

Knuth describes `MXOR`/`MOR` instructions in TAOCP 1.7.3 with this semantic. Cray MTA/XMT had them. (Cray X1 even had a full 64x64 bit matrix multiply.) Detailed analysis of cost and usefulness of those instructions is still outstanding. Many of the textbook examples can be solved with `zip`+`grev` with either less hardware cost, or in fewer cycles. (A 8-cycle implementation of the bit matrix ops is pretty straight forward and *shouldn't* be too expensive, but I have not actually built such a core yet.)

~ Clifford

*add your comments here*