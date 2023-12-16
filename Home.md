Welcome to the BirdMatchingGame wiki!

Here it is in all its glory!

![Bird_Game_Board](https://github.com/smcc007/BirdMatchingGame/assets/1621048/4da3969f-9b7b-417a-ba63-2efcdd5a10a3)

Buried underneath a pile of long abandoned board games, this seemingly simple puzzle's solution has still evaded my best manual efforts.

The solution of course is to build a program that solves this puzzle for me.

## The Game!
* The cards are to be laid out in a 3 x 3 grid
* Rotate the cards in position or move the cards to various positions in the grid so that each interior edge shows a complete bird of matching colours. i.e. red head and read tail.

## How Big is the solution space?
Of course my first approach to solve this puzzle is brute force. Go through each and every possible permutation of the board
Don't worry I'm using Rust, I'm sure it will be fine. Maybe.
Rust is "fast" and safe, and is great a parallelization.

I hope it is fast because the upper bound on the number of configurations in this puzzle is: 

This was calculated in 2 steps:
1.) Use a base 4 counting system: 
Instead of a 3x3 grid, let's lay the cards out in a straight 1x9 pattern.

|1|2|3|4|5|6|7|8|9|

Each card has 4 rotations before it returns back to it's initial orientation. This is just like a binary or base 10 system.
For a binary (base 2) system with 3 positions, here are all the permutations counting up.
| # | Base 2 Counting | Base 10 Counting | Base 4 Counting |
|---|-----------------|------------------|-----------------|
|1| 0 0 0| 0 0 | 0 0 |
|2| 0 0 1| 0 1 | 0 1 |
|3| 0 1 0| 0 2 | 0 2 |
|4| 0 1 1| 0 3 | 0 3 |
|5| 1 0 0| 0 4 | 1 0 |
|6| 1 0 1| 0 5 | 1 1 |
|7| 1 1 0| 0 6 | 1 2 |
|8| 1 1 1| 0 7 | 1 3 |
|9| | 0 8 | 2 0|
|10| | 0 9 | 2 1
|11| | 1 0 | 2 2
|12| | 1 1 | 2 3
13 ||.| 12 | 3 0|
14 ||13 | 3 1|
15 ||14 | 3 2|
|.||.|.| . .|
|.||.|.| . .|
|.||.|.| . .|
|.||.|.| . .|
|100|.|99|

Looking at this table, you can see a simple pattern emerging.
The largest number can be summarized as follows:  $` base^{positions} -1 `$.

So for our case, $`base = 4$` and $`positions = 9$`
$` 4^9 -1 = 262,143 `$ distinct configurations.

## But wait! There's more:
There are 262, 143 configurations for a single 9x1 row.
However, given each card has different bird parts on it, its position in that 1x9 row is also important.

So this configuration: |1|2|3|4|5|6|7|8|9| has 262, 143 combinations.
This configuration:    |1|3|2|4|5|6|7|8|9| also has 262, 143 combinations.
And also this          |9|3|2|4|5|6|7|8|2| also has 262, 143 combinations

etc., etc.

2.) Calculate the total number of permutations for the cards position.
This is a basic statistic calculation called "permutations" and is calculated using the factorial operator "!".

For a set of 9, elements the total number of permutations is $` 9! = 9*8*7*6*5*4*3*2*1 = 362,880 `$

For a grand total of: 95, 126, 451, 840 distinct combinations. This certainly explains why someone buried this puzzle in the bottom of a chest and why I haven't solved it on a weekend at the cottage.

## Caveats(There must always some.):
With the brute force approach I have ignored symmetry of the configurations that would reduce the solution space.
I did say, I was calculating the upper bound tough.Feel free to to scroll up and check for yourself.

Phew, I got out of that mathematical quagmire. From this simple example though:
|1|2|3|4|5|6|7|8|9|
|9|8|7|6|5|4|3|2|1|

will yield the same result. If the solution exists in one, then it exists in the other. 

I'm not sure how to systematically identify these types of symmetries. The target at the moment is to enforce brute force.

