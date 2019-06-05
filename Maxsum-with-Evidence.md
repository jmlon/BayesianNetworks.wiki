# Maxsum with Evidence

## The problem
Given joint probability distribution of _n_ discrete random variables:

<a href="https://www.codecogs.com/eqnedit.php?latex=$P(x_1,x_2,\ldots,x_n)$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$P(x_1,x_2,\ldots,x_n)$" title="$P(x_1,x_2,\ldots,x_n)$" /></a>

and some observed states

<a href="https://www.codecogs.com/eqnedit.php?latex=$x_i&space;=&space;s_i$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$x_i&space;=&space;s_i$" title="$x_i = s_i$" /></a> for some _i's_

we are interested in finding the state that maximizes the distribution with the observed variables and the probability corresponding to this state:

<a href="https://www.codecogs.com/eqnedit.php?latex=\mathbf{x^{max}}&space;=&space;\arg&space;\max_\mathbf{x}&space;p(x_1,\dots,x_i=s_i,\ldots)\\&space;p(\mathbf{x^{max}})&space;=&space;\max_\mathbf{x}&space;p(x_1,\dots,x_i=s_i,\ldots)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mathbf{x^{max}}&space;=&space;\arg&space;\max_\mathbf{x}&space;p(x_1,\dots,x_i=s_i,\ldots)\\&space;p(\mathbf{x^{max}})&space;=&space;\max_\mathbf{x}&space;p(x_1,\dots,x_i=s_i,\ldots)" title="\mathbf{x^{max}} = \arg \max_\mathbf{x} p(x_1,\dots,x_i=s_i,\ldots)\\ p(\mathbf{x^{max}}) = \max_\mathbf{x} p(x_1,\dots,x_i=s_i,\ldots)" /></a>





