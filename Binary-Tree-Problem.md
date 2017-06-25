### idea:  
> recursion: left/right subtree, use helper function   
dfs/bfs      
top-down      
bottom up       

### 100 Same Tree 
_input_: Given two binary trees                 
_output_: check if they are equal or not.             
Two binary trees are considered equal if they are structurally identical and the nodes have the same value.                   
**method 1**: recursion O(n) time and O(n) space (considering skewed tree)        
if both are null true, if only one is null false
r1.val = r2.val and sameTree(r1.left, r2.left) and sameTree(r1.right, r2.right)         
**method 2**: iteration using only one queue/stack       
```
initially pstack.offerFirst(p), qstack.offerFirst(q)      
while both stack are not null   
     pollFirst pstack and qstack,  (or pollLast pqueue, qqueue)       
     if both null continue       
     if both not null and value are equal       
        pstack.offerFirst(pn.right),(pn.left); qstack.offerFirst(qn.right),(qn.left)             
        pqueue.offerFirst(pn.left),(pn.right); qqueue.offerFirst(qn.left),(qn.right)       
     else return false  
return true
```  
**method 3**: skip null node and if size not same return false      
```
if p != null pstack.offerFirst(p), if q != null qstack.offerFirst(q) 
while both stack are not null   pollFirst pstack and qstack,         
     pollFirst pstack and qstack check if values are not equal return false
     if pn.right not null: pstack.offerFirst(pn.right); 
     if qn.right not null: qstack.offerFirst(qn.right) check size              
     if pn.left not null: pstack.offerFirst(pn.left); 
     if qn.left not null: qstack.offerFirst(qn.left) check size   
return pstack.size() = qstack.size()
```  
### 101 Symmetric Tree 
_input_: TreeNode root           
_output_: boolean true or false       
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

### 104. Maximum Depth of Binary Tree
_input_: the root of a binary tree      
_output_: the maximum depth of the tree, i.e., the number of nodes along the longest path from the root node down to the farthest leaf node.       
method 1: iterative bfs (queue)      
level order traversal，count the levels        
method 2: recursion:     
* base case: the tree is empty: if (root == null) return 0      
* recursive call: if the tree is not empty, return 1 + max(getDepth(root.left), getDepth(root.right))     

### 111. Minimum Depth of Binary Tree
_input_: the root of a binary tree        
_output_: the minimum depth, i.e., the number of nodes along the shortest path from the root node down to the nearest leaf node.
method 1: iterative BFS (queue) O(n) time and O(n) space (worst)        
level order traversal，count the levels, if there is a leaf node, return the current depth          
if there is a node that less than 2 child nodes, return the level number 
method 2: recursion: dfs，
* base case: the tree is empty: if (root == null) return 0
* recursive call:       
given the two subtree depth, if both are not empty, return the smaller one + 1.       
if one is empty, we must get the length of path from root to leaf, and get the larger depth + 1
```
     if (root is null) return 0
     minLeftDepth = minDepth(root.left); minRightDepth = minDepth(root.right);
* 1) if(root.left != null && root.right != null) return Math.min(minLeftDepth, minRightDepth) + 1;
     return Math.max(minLeftDepth, minRightDepth) + 1;
* 2) return 1 + (Math.min(minLeftDepth, minRightDepth) > 0 ? 
                Math.min(minLeftDepth, minRightDepth):  Math.max(minLeftDepth, minRightDepth);
* 3) return(minLeftDepth== 0 || minRightDepth== 0) ? minLeftDepth + minRightDepth + 1: //larger length + 0
                                            Math.min(minLeftDepth, minRightDepth) + 1;
* 4) if (root.left = null) return 1 + minRightDepth  //longer path
     if (root.right = null) return 1+ minLeftDepth   //longer path
     return 1 + Math.min(minLeftDepth,minRightDepth)
```
### 110. Balanced Binary Tree     
_input_: TreeNode root        
_output_: boolean true or false (diff of left/right subtree <= 1)       
_corner case:_ null input -> true   
**method 1**: top down check         
recursively get the height of left/right subtree       
check if their difference <= 1 and left/right subtree is balanced        
**method 2**: bottom up check O(n) time O(n) space                   
from the leaf node, if we met a not balanced subtree (-1 or height diff > 1), we just return -1 instead of height      
//or use a warpper class to get boolean (isBalanced) and height        

### 114. Flatten Binary Tree to Linked List           
_input_: TreeNode root, _output_: flatten it to a linked list in-place       
_corner case:_ null input -> return   
**method 1**: recursion         
flatten left subtree and right subtree,      
set left subtree null, set right subtree the original left subtree,       
traverse to the right leaf node, set its right child as the original right subtree        
**method 2**: iterative method  DFS                    
each time add the child (right child first) into stack if they are not null     
set the left child to be null, while the stack is not empty, pop the node to the right child    
until the stack is empty, add the null node as the right leaf        

### LeetCode 404. Sum of Left Leaves     
_input_: TreeNode root, _output_:  sum of all left leaves in a given binary tree.       
_corner case:_ null input -> return 0     
_essence_: check the left leaf, (left node of the parent node, leaf node: children are both null)     
**method 1**: recursion DFS   
 ```  
if the node is null return 0      
result = 0
if the node's left child node is not null
    if the node's left child is a leaf node, we add its value to result    
    else result = result + sumLeftLeaf(node.left)
result = result + sumLeftLeaf(node.right)
return result
  ```     
**method 2**: BFS/DFS (use queue or stack)     
if the node.left != null and node.left.left = node.left.right = null, add the value to the result    
iterate the tree                     
**method 3**: improve method1 by avoiding nodes below:                         
if the node.left is a left leaf node, we do not need to add it       
if the node.right is a leaf node, we do not need to add it           

### LeetCode 222. Count Complete Tree Nodes
In a complete binary tree every level, except possibly the last, is completely filled, and all nodes in the last level are as far left as possible. It can have between 1 and 2h nodes inclusive at the last level h.
_input_: TreeNode root of a tree   _output_: the number of all nodes       
**method 1**: brute force, count all the nodes of a binary tree (dfs: queue/ bfs: stack, recursion)       
not use the property of complete binary tree        
**method 2**: divide and conquer: check leftmost and rightmost path       
find the full subtreeget the full subtree and add number: 分别求左右最深节点的深度           
leftmost path len = rightmost path len: the subtree is full tree and node count = 1 >>left_height -1,      
leftmost path len > rightmost path len: nodes count = 1 +  countNode(root.left) + countNode(root.right)          
**method 3**: 求左右子树的最左节点的深度        
left_height = right_height: left subtree is complete, return 1 + (2 ^ leftHeight - 1) +countNodes(root.right)       
leftHeight >rightHeight: right subtree is complete, return 1 + (2 ^ rightHeight - 1) +countNodes(root.left)        
     
