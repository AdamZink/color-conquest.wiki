### Color Conquest

The goal is to have 2 or more colors struggling against each other to eliminate the other colors.

In the grid of play, each square can be occupied by any number of any color.

On each round, each color unit can do one of 3 things:
Stay in place and wait for next round
Move to an adjacent square (up down left right or diagonal if no obstruction)
Attack other color on square if present

Cellular automaton used to determine which of the 3 move types to make each round, then each move is evaluated to generate state for next round.
* Type 1 - stay in place
* Type 2 - move in any of 4 adjacent directions (not diagonal)
* Type 3 - attack

If move is chosen, any attacking opposition units have a chance to attack first. Probability of success is half of normal since on the moving target reduces accuracy.

If attack is chosen, an opposing unit is chosen to attempt attack. Units stationary or attacking have first priority (stationary/nearby), and units moving have second priority, i.e. no moving units are targeted until all others are targeted.

Each unit has attributes:
* Color, i.e. hue (constant)
* Skill - Gain 1 experience per each successful attack. Experience used to derive:
1. Accuracy (starts at a value like 0.5, then increases after successful attack up to max value like 0.9 or 1. This represents experience for veteran units
2. Evasiveness/defense (starts at 0.1 and goes up to 0.5 or lower value. This gives unit a random chance to dodge each attack that it is targeted)

