### Summary
* In BFS 
   * level order; 1 level at a time, when you push a node into the Queue it means the parent has already been visited
   * State of the node in Queue is all visited
   * popped node will tell us the order in which it was visited
* In DFS 
   * inorder; root visited before child, when you push a node into the Stack it means its parent has already been visited (1)
   * State of the node in the Stack is not all visited
   * You only visit the node when you pop it and push all the children. Again (1) is preserved
   * In DFS you  want to reach deepest node first, meaning you want to finish a deepest subtree before backtracking and moving to other subtree. Purpose of stack is it maintains reference to the siblings and the parents of the subtree in the last in first out order. Meaning, you want to check all the child of the node before you can have no more path, and backtrack, thus searching deepest node. 

* DFS vs BFS
   * Queue and Stack makes sure that BFS is level order and DFS is inorder
        

### Problems
* To learn how to customize graph traversal, I will solve as many problems as I can
   * [Rushmore](https://open.kattis.com/problems/secretchamber) 
      * Solution: Reachability
      * Customization: Using BFS; start from source and check whether popped node from Queue equals the the target
