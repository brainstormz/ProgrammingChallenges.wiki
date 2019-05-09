* As name suggest, it's mainly used for searching
* It impose restriction on type of data a node can contain
   * all left subtree of a node contains nodes with keys less than the current node key
   * all right subtree of a node contains nodes with keys greater than current node Key
   * Both left and right subtree must also be BST
* Main operation in BST
   * Find/ Find Minimum / Find Maximum
   * Insert
   * Delete
* Auxillary Operation in BST
   * checking whether a given tree is BST
   * find kth smallest element
   * sorting the elements of binary search tree
* Other notes:
   * In order traversal produces sorted list
   * we always process left subtree --> root --> right 
       * Depending on the problem we may only need to change root data
   * If we search for an element and left subtree is less than the element we are searching, then skip it. It's not found there
   * Basic operation on BST is proportional to the height of the tree. If it has a property of being binary then operation will take ``` Theta (log  n ) ```
   * If it's not BST, but is a skewed tree, it may take ``` Theta (n) ``` as you may need to search every node if the node  is at the end
