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