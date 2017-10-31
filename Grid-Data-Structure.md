The grid will be a 4 dimensional numpy array, indexed in order below:
1. Row number (range is height of grid)
2. Column number (range is width of grid)
3. Color number (range is the number of colors competing in the grid)
4. Attributes - hue and experience are the only two attribute for now (range is number of attributes, i.e. 2)

<br />

Example: 3x3 grid with 2 colors and 2 attributes

`grid = numpy.zeros(shape=(3,3,2,2))`
