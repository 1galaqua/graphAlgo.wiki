We compare the results from the implementation in java and python .The algorithms are not the same we made some improvement in this assignment.

### The results from the previous assignment:

* Graph size--|---center--|-shortestPath--|-load------|-save
* 1000--------|--23.572s--|-7.22s (20,50)-|539ms-----|127ms
* 10 000------|--timeout--|-7.99s (20,50)-|1.431s-----|1.45s
* 100 000-----|--timeout--|-11min21s(20,50)|12.434s|127ms


### the results from this assignment:

* Graph size--|--center--|-shortestPath-----|-load----|-save
* 1000--------|-37.159s--|-0.075s (20,50)---|-0.029s--|-0.24s
* 10 000------|-timeout--|-7s99ms (20,50)-|0.380s---|-13.089s
* 100 000----|-timeout--|-11min21s(20,50)|20.706s--|-memory error