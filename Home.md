# Welcome to the pancircs wiki! (Under development)
PanCircs is a library to plot data directly from pandas dataframes in form of circular graphs using Matplotlib library. Data values, relationships and groups can be plotted at the same time. This form of graphs is especially useful for bioinformatics and neuroscience.

# Usage
Circular graphs can be plotted through one line command. Currently, three types of circular plot are available: Value circles, Patch circles, Connection circles.

## Value circles
Value circles serve for plotting values characterizing each node in the circle.

### Histogram circle
Histogram circle can be used to plot values for each node. In case there are more values for individual nodes either mean or median can be plotted. The value can be coded in color, bar height or opacity.

TODO - insert example image

### Heat map circle
Heat map circle serves for plotting values for each node that are subdivided into bins. In case there are more values for for each bin either mean or median can be plotted. The values in each bin can be coded in color or opacity.

TODO - insert example image

## Patch circles
Patch circles serve for marking groups of nodes.

TODO - insert example

## Connection circles
Connection circles serve for plotting relationships between nodes.

### Connection circle
Connection circle creates connections between individual nodes. Causality can be expresed by arrows automatically attached to each connection. The values (connection strengths) can be coded in color, opacity or line width.

TODO - insert example

# For developers