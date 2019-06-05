# Maxsum with Evidence

## The problem
Given joint probability distribution of _n_ discrete random variables:

<a href="https://www.codecogs.com/eqnedit.php?latex=$P(x_1,x_2,\ldots,x_n)$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$P(x_1,x_2,\ldots,x_n)$" title="$P(x_1,x_2,\ldots,x_n)$" /></a>

and some observed states

<a href="https://www.codecogs.com/eqnedit.php?latex=$x_i&space;=&space;s_i$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$x_i&space;=&space;s_i$" title="$x_i = s_i$" /></a> for some _i's_

we are interested in finding the state that maximizes the distribution with the observed variables and the probability corresponding to this state:

<a href="https://www.codecogs.com/eqnedit.php?latex=\mathbf{x^{max}}&space;=&space;\arg&space;\max_\mathbf{x}&space;p(x_1,\dots,x_i=s_i,\ldots)\\&space;p(\mathbf{x^{max}})&space;=&space;\max_\mathbf{x}&space;p(x_1,\dots,x_i=s_i,\ldots)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mathbf{x^{max}}&space;=&space;\arg&space;\max_\mathbf{x}&space;p(x_1,\dots,x_i=s_i,\ldots)\\&space;p(\mathbf{x^{max}})&space;=&space;\max_\mathbf{x}&space;p(x_1,\dots,x_i=s_i,\ldots)" title="\mathbf{x^{max}} = \arg \max_\mathbf{x} p(x_1,\dots,x_i=s_i,\ldots)\\ p(\mathbf{x^{max}}) = \max_\mathbf{x} p(x_1,\dots,x_i=s_i,\ldots)" /></a>

## The algorithm
To solve the problem, we start by representing the joint probability distribution (JPD) as a [factor graph](https://en.wikipedia.org/wiki/Factor_graph). In the factor graph we have two kinds of nodes: _Variable nodes_ represent the random variables in the joint probability distribution and _factor nodes_ correspond to the factors resulting from the factorization of the JPD.

The *Maxsum* algorithm is a message passing algorithm which starts at a root node and propagates messages to all other nodes. A _root node_ is a degree one node, such that it does not depend on the state of other variables in the graph. Thus, any _root_ can be used for starting the message passing process. As a matter of fact, all the roots have to send messages to their neighbors. As messages arrive, internal nodes can determine if they have all the necessary messages to compute the output message to their neighbors and so on.

The algorithm is implemented as a breath-first search, starting from the roots and then discovering neighbor nodes. Discovered neighbors are added to a queue of "to visit" nodes. When visited, the node checks if it has received the messages it needs to compute messages to its neighbors, and if so, computes and sends the messages.







