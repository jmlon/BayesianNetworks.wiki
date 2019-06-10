#SumProduct algorithm

## Problem
Given joint probability distribution of _n_ discrete random variables:

<a href="https://www.codecogs.com/eqnedit.php?latex=$P(x_1,x_2,\ldots,x_n)$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$P(x_1,x_2,\ldots,x_n)$" title="$P(x_1,x_2,\ldots,x_n)$" /></a>

we need to find the marginal distribution with respect to a single variable, possible conditioned on the state of some variables (observations)

<a href="https://www.codecogs.com/eqnedit.php?latex=p(x_i&space;|&space;x_j)&space;=&space;\sum_{\mathbf{x}&space;\setminus&space;x_i}&space;p(\mathbf{x}&space;|&space;x_j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p(x_i&space;|&space;x_j)&space;=&space;\sum_{\mathbf{x}&space;\setminus&space;x_i}&space;p(\mathbf{x}&space;|&space;x_j)" title="p(x_i | x_j) = \sum_{\mathbf{x} \setminus x_i} p(\mathbf{x} | x_j)" /></a>

where the summation is over all states with the given x_i.

The SumProduct algorithm provides an efficient way to find the marginal distributions.

## Algorithm
To solve the problem, we start by representing the joint probability distribution (JPD) as a [factor graph](https://en.wikipedia.org/wiki/Factor_graph). In the factor graph we have two kinds of nodes: _Variable nodes_ represent the random variables in the joint probability distribution and _factor nodes_ correspond to the factors resulting from the factorization of the JPD.

The *SumProduct* algorithm is a message passing algorithm which starts at a leaf node and propagates messages to all other nodes. A _leaf node_ is a degree one node, such that it does not depend on the state of other variables in the graph. Thus, any _leaf_ can be used for starting the message passing process. The algorithm works on any polytree by starting the message passing process at all the leaves. As messages arrive, internal nodes can determine if they have all the necessary messages to compute the output message to their neighbors and so on.

The algorithm is implemented as a breath-first search, starting from the leaves and then discovering neighbor nodes. Discovered neighbors are added to a queue of "to visit" nodes. When visited, the node checks if it has received the messages it needs to compute messages to its neighbors, and if so, computes and sends the messages.

### Initialization
Find the set of degree one nodes -> leaf nodes  
Compute messages for leaf nodes and deliver to neighbors. Assume _k_ is the dimensionality of variable _x_.  
Message from a factor node (![image](https://user-images.githubusercontent.com/959716/58972134-792cfb00-8782-11e9-8a8f-2bebf4db6b20.png) vector): ![image](https://user-images.githubusercontent.com/959716/59229058-074c1b80-8b9f-11e9-9add-ebb5fa69542b.png)

Message from unobserved variable (![image](https://user-images.githubusercontent.com/959716/58972134-792cfb00-8782-11e9-8a8f-2bebf4db6b20.png) vector): ones vector

Message from observed variable:
<a href="https://www.codecogs.com/eqnedit.php?latex=\mu_{x&space;\rightarrow&space;f}(x)&space;=&space;\begin{cases}&space;1&space;&&space;\text{&space;if&space;}&space;x=\textrm{the&space;observed&space;state}&space;\\&space;0&space;&&space;\text{&space;if&space;}&space;x=\textrm{other&space;states}&space;\end{cases}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu_{x&space;\rightarrow&space;f}(x)&space;=&space;\begin{cases}&space;1&space;&&space;\text{&space;if&space;}&space;x=\textrm{the&space;observed&space;state}&space;\\&space;0&space;&&space;\text{&space;if&space;}&space;x=\textrm{other&space;states}&space;\end{cases}" title="\mu_{x \rightarrow f}(x) = \begin{cases} 1 & \text{ if } x=\textrm{the observed state} \\ 0 & \text{ if } x=\textrm{other states} \end{cases}" /></a>

### Message propagation

Messages from a variable node _x_ to a factor node _f_:

<a href="https://www.codecogs.com/eqnedit.php?latex=\mu_{x_i&space;\rightarrow&space;f_t}(x_i)&space;=&space;\prod_{f_l&space;\in&space;ne(x_i)&space;\setminus&space;f_t}&space;\mu_{f_l&space;\rightarrow&space;x_i}(x_i)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu_{x_i&space;\rightarrow&space;f_t}(x_i)&space;=&space;\prod_{f_l&space;\in&space;ne(x_i)&space;\setminus&space;f_t}&space;\mu_{f_l&space;\rightarrow&space;x_i}(x_i)" title="\mu_{x_i \rightarrow f_t}(x_i) = \prod_{f_l \in ne(x_i) \setminus f_t} \mu_{f_l \rightarrow x_i}(x_i)" /></a>

Messages from a factor node to a variable node: 
Compute the marginal probability with respect to the target variable. Let _ne(f_s)_ be the set of neighbor variables of _f_s_.  We compute the products of messages from the neighbors (excluding _x_i_) and the corresponding factor. Then we take the sum of all these products (excluding the target variable). 

<a href="https://www.codecogs.com/eqnedit.php?latex=\mu_{f_s&space;\rightarrow&space;x_i}(x_i)&space;=&space;\sum_{x_j&space;\in&space;ne(f_s)&space;\setminus&space;x_i}&space;\left&space;(&space;f(\mathbf{x})&space;\prod_{x_j&space;\in&space;ne(f_s)&space;\setminus&space;x_i}&space;\mu_{x_j&space;\rightarrow&space;f_s}(x_j)&space;\right&space;)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu_{f_s&space;\rightarrow&space;x_i}(x_i)&space;=&space;\sum_{x_j&space;\in&space;ne(f_s)&space;\setminus&space;x_i}&space;\left&space;(&space;f(\mathbf{x})&space;\prod_{x_j&space;\in&space;ne(f_s)&space;\setminus&space;x_i}&space;\mu_{x_j&space;\rightarrow&space;f_s}(x_j)&space;\right&space;)" title="\mu_{f_s \rightarrow x_i}(x_i) = \sum_{x_j \in ne(f_s) \setminus x_i} \left ( f(\mathbf{x}) \prod_{x_j \in ne(f_s) \setminus x_i} \mu_{x_j \rightarrow f_s}(x_j) \right )" /></a>

### Marginal distribution
When a variable node has received messages from all its neighbors, the marginal is the product of the messages received:

<a href="https://www.codecogs.com/eqnedit.php?latex=p(x_i)&space;=&space;\prod_{f_s&space;\in&space;ne(x_i)}&space;\mu_{f_s&space;\rightarrow&space;x_i}(x_i)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p(x_i)&space;=&space;\prod_{f_s&space;\in&space;ne(x_i)}&space;\mu_{f_s&space;\rightarrow&space;x_i}(x_i)" title="p(x_i) = \prod_{f_s \in ne(x_i)} \mu_{f_s \rightarrow x_i}(x_i)" /></a>

Similarly in the case of having observations of some of the variables.

## Computational complexity
For polygraphs, the number of edges in the graph is _n-1_, and there are two message exchanges over each node. Thus, the total number of messages is <a href="https://www.codecogs.com/eqnedit.php?latex=2(n-1)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?2(n-1)" title="2(n-1)" /></a>, _i.e._, linear in the number of nodes.





