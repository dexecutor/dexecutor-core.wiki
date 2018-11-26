## Level 0
Dexecutor Works with **5** components, of which **2** has to be provided by client _(Executor Service, Task Provider)_, **1** _(Graph)_ is internally created, and the rest of the **2** _(Traversar [for printing the graph] and Validator [for validating the constructed graph])_ are optional (Uses system default if not provided by client)

[![Dexecutor Level 0](https://i.postimg.cc/j2GsXNQM/dexecutor-level-zero.png)](https://i.postimg.cc/j2GsXNQM/dexecutor-level-zero.png)


### Graph

A graph is a collection of nodes with edges describing relationship among them

#### A Node

A node has a set of incoming and outgoing edges
![Dexecutor Node](https://s14.postimg.org/lqbpycn9t/dexecutor_node.png)

Graph is used by Dexecutor to represent task relationship and dependencies among tasks, to do this Dexecutor uses very minimal information (Unique ID)  to construct nodes.

### Task Provider

After the graph construction is done, when it comes to tasks execution, Dexecutor would consult TaskProvider to fetch the task and execute at that time.

### Execution Engine

Execution Engine is where the tasks would run, Default implementation works with Java's Executor Service, However it can be easily extended to run in any (distributed) environment, 

### Validator

A Validator validates the graph for correctness after its construction, for example checking for cyclic relationship.

### Traversar

A Traversar comes handy if would like to see how the graph is constructed, for example you would do level order traversal to print the graph

## Level 1
Clients would be directly/indirectly interacting with this components through Dexecutor API 

[![Dexecutor Level One](https://s6.postimg.org/l4pksr4sx/dexecutor_level_one.png)](https://postimg.org/image/7b183pc7h/)

Here is simplified process
[![Dexecutor Sequence  I.png](https://s6.postimg.org/najvn989d/Dexecutor_Sequence_I.png)](https://postimg.org/image/aj5pgqyh9/)

Here is little more detailed one

[![Dexecutor Sequence II.png](https://s6.postimg.org/xynmm3i8h/Dexecutor_Sequence_II.png)](https://postimg.org/image/x94u9qhot/)