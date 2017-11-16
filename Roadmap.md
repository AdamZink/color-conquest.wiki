### Future enhancements (roughly in order of which would be implemented first)

<br />

Group hues into teams (instead of only allowing free for all)
- Could have similar hues, 100 / 120 /140 all be on the same team against 220 / 240/ 260 for more variety of colors rendered
- Add a Color class with attributes hue and team? Then Grid.hueList can be a list of Colors

<br />

Allow swapping of the moveDictionary based on events in time, e.g. to choreograph with music video

<br />

Support “fast forwarding" to skip video frames
- Each round would still be computed, but only every X rounds would be rendered as a png

<br />

Add native python SVG to PNG library
- Try pyrsvg?

<br />

Add environmental layer(s) to the grid under the color layers
- Make more flexible simulations, e.g some populations cannot survive in an area but others can
- In addition to attacks by other teams, the units can be lost by increasing probability in toxic areas of grid
- Add cell toxicity to the encodedNeighborhood so moves are based not only on units but environment risk
- Another layer above environment could be resources (either a fixed quantity, or steadily increasing quantity). Also add resources to encodedNeighorhood

<br />

Improve accuracy of initial move choices?
- Instead of always choosing randomly, check if there is a similar encodedNeighborhood, and use those move probabilities (this sets up for learning algorithm that adjusts probabilities based on simulation success)
