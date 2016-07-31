# Usage
Circular graphs can be plotted through one line command. The library is universal and can be used for any kind of scientific or engineering data.

Currently, three types of circular plot are available: Value circles, Patch circles, Connection circles.

## Value circles
Value circles serve for plotting values characterizing each node in the circle.

### Histogram circle
Histogram circle can be used to plot values for each node. In case there are more values for individual nodes either mean or median can be plotted. The value can be coded in color, bar height or opacity.

![Connection circle](https://raw.githubusercontent.com/cimbi/pancircs/master/examples/example_pics/val_hist.png)

### Heat map circle
Heat map circle serves for plotting values for each node that are subdivided into bins. In case there are more values for for each bin either mean or median can be plotted. The values in each bin can be coded in color or opacity.

![Connection circle](https://raw.githubusercontent.com/cimbi/pancircs/master/examples/example_pics/val_heat.png)

## Patch circles
Patch circles serve for marking groups of nodes.

![Connection circle](https://raw.githubusercontent.com/cimbi/pancircs/master/examples/example_pics/patch.png)

## Connection circles
Connection circles serve for plotting relationships between nodes.

### Connection circle
Connection circle creates connections between individual nodes. Causality can be expresed by arrows automatically attached to each connection. The values (connection strengths) can be coded in color, opacity or line width.

![Connection circle](https://raw.githubusercontent.com/cimbi/pancircs/master/examples/example_pics/conn.png)

![Connection circle](https://raw.githubusercontent.com/cimbi/pancircs/master/examples/example_pics/conn_causal.png)

## Combination
Circles can be combine together. User just has to be careful with the radius of each circle.

![Combination of circles](https://raw.githubusercontent.com/cimbi/pancircs/master/examples/example_pics/comb.png)