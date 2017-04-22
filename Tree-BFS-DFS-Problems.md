## Level Order Traversal of Binary Tree       
BFS: queue traversal + partition the nodes in the queue into levels (use size, seperator char)       
DFS: use helper(root, result, level), applied for problems with info for all levels       
when level = result.size (new list for current level), else append node to current level (already has list for current level)      
### LeetCode 199. Binary Tree Right Side View       
_input_: root of a tree, _output_: the bottom left tree value.       
_corner case_: empty tree -> minimum  Integer      
**method 1**: BFS + queue + size as seperator      
each time traverse a level (from left to right), record the last node in each level      
each time traverse a level (from right to left), record the first node in each level         
**method 2**: BFS + deque     
each time before traversing a level (from left to right), record the value of peekLast()           
each time before traversing a level (from right to left), record the value of peekFirst()                
**method 3**: DFS + helper function      
each time check the level of the traversed node, if the node is at a new level, add it into the result list,    
traverse the node from right to left (first insert right child)             

### LeetCode 513. Find Bottom Left Tree Value         
_input_: root of a tree, _output_: the bottom left tree value.       
_corner case_: empty tree -> minimum  Integer      
**method 1**: BFS + queue + size as seperator      
each time traverse a level, update the result as the first node value of the current level        
**method 2**: BFS + queue     
each time traverse the level from right to left, only get the last node as the result             
**method 3**: DFS + helper function      
for each node, we record the info of its depth and bottom left node value (use a class NodeInfo/int[2]       
  ``` 
 NodeInfo helper (TreeNode, parentValue)   
if node is null return new NodeInfo(0, parentValue)    
get the left/right = helper(node.left/right, node.val)  
return  left.depth >= right.depth? new NodeInfo(left.depth + 1, left.leftBottomVal) : new NodeInfo(right.depth + 1, right.leftBottomVal);        
  ``` 
### LeetCode 515. Find Largest Value in Each Tree         
_input_: root of a tree, _output_: a list of largest value in each row of a binary tree.      
_corner case_: empty tree -> empty list      
**method 1**: BFS + queue      
each time traverse a level, get the max number and add it into the result list      
**method 2**: DFS + helper function      
each time check the level of the traversed node, if the node is at a new level, add it into the result list,    
else update(set) the ith level value with the current maximum         



