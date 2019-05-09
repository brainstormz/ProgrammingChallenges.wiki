* Function takes input and produces an output, but ADT is dynamic and periodically receives commands in which it can react in a certain way that reflects its history
* In java it's implemented using Object, and user don't have access to internal state and operation ``` information hiding ```
* Using ADT also automatically tells the reader of the code, what the purpose of the data structure is
* Example ADT: lists, stacks, queues, priority queues, graph, tree and sets

### List ADT
* Array Implementation
   * List can be stored in an array, in which every index has an element
   * Need to allocate some fixed size when initialized
   * access take constant time, but insertion/deletion may take at worst case ``` theta(n) ``` because you need to shift all other elements
* LinkedList
   * Don't have to allocate fixed memory during initialization (expanded or shrunk as needed)
   * insertion and deletion may take ``` Theta(n) ```
* Tree
   * Balance between advantage of array and linked list is using ``` Heap ```
   * Heaps can do every operation in ``` Theta(logn) ```

### Stack ADT 
* Use: Last in first out (LIFO), used for recursion, parsing and backtracking
* Operations: All operation are constant time; push and pop
* Implementation: Array and LinkedList
   * In array, loop invariant is to make sure ``` var top ``` contains index to the top of the stack

### Queue ADT
* Use: First in first out (FIFO), used for queue of jobs in OS, network hub with queue of packet to transmit
* Implementation:
   * Array: we use two variables ``` var rear ``` ``` var front ```. If ``` front ``` is at index 0, then for every insertion, other elements must be moved, which cost time. So, we can make array into a circular array, such that when there is an insertion, ``` var rear ``` increments index, when you remove an element, ``` var front ``` increments index. 

### Priority Queue ADT:
* Similar to FIFO Queue, but each element has a priority, thus when inserted it can move to the front of the queue if it has higher priority.
* Implementation:
   * Heaps, AVL, Red-black
   * Operations are ``` Theta (log n) ```


