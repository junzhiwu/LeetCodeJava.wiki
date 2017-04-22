### LeetCode 101 Symmetric Tree 
_input_: TreeNode root, _output_: boolean true or false       
_corner case:_ null input -> true       
**method 1**: recursion O(n) time and O(n) space (considering skewed tree)        
main method: check root = null and isSymmetric(left, right)
symmetric(left, right): both null or left.val = right.val and isSymmetric(left.left, left.right) and isSymmetric(right.left, right.right)      
**method 2**: level order traversal  O(n) time O(n) space             
for each level, use two queues to store the left and right subtree for each node    
leftSubtree is tracked from left, right subtree is tracked from right      
**method 3**: improved: use only one Deque/queue/stack       
initially offerLast(left and right),        
stack: each time pollLast the right, left node, then offerLast left.left, right.right, left.right, right.left      
queue: each time pollFirst the left, right node, then offerLast left.left, right.right, left.right, right.left        
deque: enquque and dequeue from two sides         
each time left = pollFirst(), right = pollLast(), then offerFirst left.right, left.left, offerLast right.right, right.left        
**method 4**: improved with no extra space     
why we need an extra space: we assume that we cannot visit two symmetric nodes in the same stack, which can be pointed in the extra data structure 
use help function with two position parameters: check whether the two nodes' value are the same        
recursion stack space, not O(1) space


## Level Order Traversal of Binary Tree       
BFS: queue traversal + partition the nodes in the queue into levels (use size, seperator char)       
DFS: use helper(root, result, level), applied for problems with info for all levels       
when level = result.size (new list for current level), else append node to current level (already has list for current level)      
### LeetCode 513. Find Bottom Left Tree Value         
_input_: root of a tree, _output_: the bottom left tree value.       
_corner case_: empty tree -> minimum  Integer      
**method 1**: BFS + queue + size as seperator      
each time traverse a level, update the result as the first node value of the current level        
**method 2**: BFS + queue     
each time traverse the level from right to left, only get the last node as result             
**method 3**: DFS + helper function      
each time check the level of the traversed node, if the node is at a new level, add it into the result list,    
else update(set) the ith level value with the current maximum      
**method 3**: DFS the tree (top down)        
each time record the traversed node with its depth and left Bottom node value,
### LeetCode 515. Find Largest Value in Each Tree         
_input_: root of a tree, _output_: a list of largest value in each row of a binary tree.      
_corner case_: empty tree -> empty list      
**method 1**: BFS + queue      
each time traverse a level, get the max number and add it into the result list      
**method 2**: DFS + helper function      
each time check the level of the traversed node, if the node is at a new level, add it into the result list,    
else update(set) the ith level value with the current maximum         



