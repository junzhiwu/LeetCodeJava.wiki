### [Morris Traversal](http://www.cnblogs.com/AnnieKim/archive/2013/06/15/morristraversal.html)         
recursion and stack for traversal: O(n) time and O(n) space         
O(1) space? how to go back to the parent node after traversing to the leaf node (assume no parent node)         
without using stack, Morris traversal build a threaded binary tree. We do not need to allocate a pointer to its predecessor and successor for each node, just use the null leaf node to point the successor or predecessor         