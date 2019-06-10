#SumProduct algorithm

## Problem
Given joint probability distribution of _n_ discrete random variables:

<a href="https://www.codecogs.com/eqnedit.php?latex=$P(x_1,x_2,\ldots,x_n)$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$P(x_1,x_2,\ldots,x_n)$" title="$P(x_1,x_2,\ldots,x_n)$" /></a>

we need to find the marginal distribution with respect to a single variable:

![image](https://user-images.githubusercontent.com/959716/59228061-7bd18b00-8b9c-11e9-99d9-2c50cac7e8c6.png)

The SumProduct algorithm provides an efficient way to find the marginal distributions.

## Algorithm
To solve the problem, we start by representing the joint probability distribution (JPD) as a [factor graph](https://en.wikipedia.org/wiki/Factor_graph). In the factor graph we have two kinds of nodes: _Variable nodes_ represent the random variables in the joint probability distribution and _factor nodes_ correspond to the factors resulting from the factorization of the JPD.

The *SumProduct* algorithm is a message passing algorithm which starts at a leaf node and propagates messages to all other nodes. A _leaf node_ is a degree one node, such that it does not depend on the state of other variables in the graph. Thus, any _leaf_ can be used for starting the message passing process. The algorithm works on any polytree by starting the message passing process at all the leaves. As messages arrive, internal nodes can determine if they have all the necessary messages to compute the output message to their neighbors and so on.

The algorithm is implemented as a breath-first search, starting from the leaves and then discovering neighbor nodes. Discovered neighbors are added to a queue of "to visit" nodes. When visited, the node checks if it has received the messages it needs to compute messages to its neighbors, and if so, computes and sends the messages.



