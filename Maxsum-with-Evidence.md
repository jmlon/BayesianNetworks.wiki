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

### Initialization
Find the set of degree one nodes -> root nodes  
Compute messages for root nodes and deliver to neighbors. Assume _k_ is the dimensionality of variable _x_.  
Message from a factor node (<a href="https://www.codecogs.com/eqnedit.php?latex=k&space;\times&space;1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?k&space;\times&space;1" title="k \times 1" /></a> vector):
<a href="https://www.codecogs.com/eqnedit.php?latex=\mu_{f\rightarrow&space;x}(x)&space;=&space;\ln&space;f(x)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu_{f\rightarrow&space;x}(x)&space;=&space;\ln&space;f(x)" title="\mu_{f\rightarrow x}(x) = \ln f(x)" /></a>  
Message from unobserved variable: <a href="https://www.codecogs.com/eqnedit.php?latex=k&space;\times&space;1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?k&space;\times&space;1" title="k \times 1" /></a> zeros vector  
Message from observed variable: <a href="https://www.codecogs.com/eqnedit.php?latex=x_i&space;=&space;\begin{cases}&space;0&space;=&space;\ln&space;1&space;&&space;\text{&space;if&space;}&space;x_{i,j}=\textrm{j&space;is&space;the&space;observed&space;state}&space;\\&space;-\infty&space;&&space;\text{&space;if&space;}&space;x_{i,j}=\textrm{not&space;observed&space;state}&space;\end{cases}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?x_i&space;=&space;\begin{cases}&space;0&space;=&space;\ln&space;1&space;&&space;\text{&space;if&space;}&space;x_{i,j}=\textrm{j&space;is&space;the&space;observed&space;state}&space;\\&space;-\infty&space;&&space;\text{&space;if&space;}&space;x_{i,j}=\textrm{not&space;observed&space;state}&space;\end{cases}" title="x_i = \begin{cases} 0 = \ln 1 & \text{ if } x_{i,j}=\textrm{j is the observed state} \\ -\infty & \text{ if } x_{i,j}=\textrm{not observed state} \end{cases}" /></a>  

### Message propagation

Messages from a variable node _x_ to a factor node _f_: A <a href="https://www.codecogs.com/eqnedit.php?latex=k&space;\times&space;1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?k&space;\times&space;1" title="k \times 1" /></a> vector with the sum of all messages, except the target node  
<a href="https://www.codecogs.com/eqnedit.php?latex=\mu_{x&space;\rightarrow&space;f}(x)&space;=&space;\sum_{l&space;\in&space;ne(x)&space;\setminus&space;f}{\mu_{f_l&space;\rightarrow&space;x}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu_{x&space;\rightarrow&space;f}(x)&space;=&space;\sum_{l&space;\in&space;ne(x)&space;\setminus&space;f}{\mu_{f_l&space;\rightarrow&space;x}}" title="\mu_{x \rightarrow f}(x) = \sum_{l \in ne(x) \setminus f}{\mu_{f_l \rightarrow x}}" /></a>

Messages from a factor node to a variable node: Compute the maximum probability with respect to all the neighbors, excluding the target node. Let _x_M_ be the vector of neighbor variables of _f_ excluding the target variable _x_.  We compute the sum of messages from the neighbors (excluding _x_) and add the log of the factor. Then take the maximum as a function of the target variable. The output is a <a href="https://www.codecogs.com/eqnedit.php?latex=k&space;\times&space;1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?k&space;\times&space;1" title="k \times 1" /></a> vector with the maximum for each possible state of the target.  
<a href="https://www.codecogs.com/eqnedit.php?latex=\mu_{f&space;\rightarrow&space;x}(x)&space;=&space;\max_{\mathbf{x_m}}&space;\left&space;[&space;\ln&space;f(\mathbf{x_m})&space;&plus;&space;\sum_{x_i&space;\in&space;ne(f)&space;\setminus&space;x}{\mu_{x_i&space;\rightarrow&space;f}(x_i)}&space;\right&space;]" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu_{f&space;\rightarrow&space;x}(x)&space;=&space;\max_{\mathbf{x_m}}&space;\left&space;[&space;\ln&space;f(\mathbf{x_m})&space;&plus;&space;\sum_{x_i&space;\in&space;ne(f)&space;\setminus&space;x}{\mu_{x_i&space;\rightarrow&space;f}(x_i)}&space;\right&space;]" title="\mu_{f \rightarrow x}(x) = \max_{\mathbf{x_m}} \left [ \ln f(\mathbf{x_m}) + \sum_{x_i \in ne(f) \setminus x}{\mu_{x_i \rightarrow f}(x_i)} \right ]" /></a>









