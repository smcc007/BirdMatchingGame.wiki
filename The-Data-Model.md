The game is simple but to effectively implement it might be more difficult.

Here is what I see:

One **board**, that contains 9 **cards** arranged in a 3x3 grid.  Each card is composed of 4 **edges**, that the values to match if they are an inner edge or ignored if an outer edge. 

An edge has a fixed value combination of [red, yellow, blue, multi] [head|tail].

## Edge

Edges have fixed values and this should be enumerated.

Edges can match other edges:
Outer edge no match. 

Inner edge:  color match 


## Cards

Will be a structure with 4 edge types and also needs a counter or orientation flag to support the number of rotations the card had undertaken in its current board position. 

## Board

3x3 Matrix (is this a standard type?) that contains a card in each position. 



