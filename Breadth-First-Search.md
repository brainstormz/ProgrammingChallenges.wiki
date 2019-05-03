* Involves search through the tree 1 level at a time
* DFS can be written as a recursive function, meaning they can cause call stack to grow to be as big as the longest path in the tree
* For DFS call stack
  * Each of the node we visit gets added to the stack
  * Once we reach the leaf node we start popping off the node
  * then we a root node and start pushing in more children onto the stack
* For BFS we need to keep a reference to all child node for every node that we visit
  * BFS uses a queue, where we add node that we discovered, but not yet visited to our queue, and come back to later
  * We use a queue because it has a property of having first in first out. Namely, when we pop a node, it will always refer back to the left node that we initially enqueued. If we had use a stack instead, pop would have returned the node of the right subtree; namely, there is no way to get back to the left subtree.
* Space-time complexity
  * visiting node is constant time. Snce we have to visit every node once, the time it will take us to use BFS is O(n), where n is number of node
  

### Key terms

* Queue, Discovered Node, Breadth

