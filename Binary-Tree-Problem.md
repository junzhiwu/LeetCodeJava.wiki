### idea:  
> recursion: left/right subtree, use helper function   
dfs/bfs      
top-down      
bottom up       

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

### LeetCode 110. Balanced Binary Tree     
_input_: TreeNode root, _output_: boolean true or false (diff of left/right subtree <= 1)       
_corner case:_ null input -> true   
**method 1**: top down check         
recursively get the height of left/right subtree       
check if their difference <= 1 and left/right subtree is balanced        
**method 2**: bottom up check O(n) time O(n) space                   
from the leaf node, if we met a not balanced subtree (-1 or height diff > 1), we just return -1 instead of height      

### LeetCode 114. Flatten Binary Tree to Linked List           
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
完全二叉树的定义如下几个特点：
* 除了最后一层，第n层的节点数等于 2 的 n 次幂（n从0开始，表示的是树的层次）
* 最后一层的节点的都集中在树的最左边
完全二叉树是一个效率特别高的数据结构，堆是一种完全二叉树或者近似完全二叉树，所以效率也很高。比如一些常用的算法：排序算法，Dijkstra算法等都需要用堆来优化。
method 1: brute force, count all the nodes of a binary tree, as above, use dfs/bfs
* do not use the property of complete binary tree
method 2: divide and conquer: 将节点数 n分解成两个n/2问题
* if the subtree is full tree, count nodes number using 1>>left_height -1, (最左叶子节点和最右叶子节点高度相同)
* else (left_height> right_height) nodes count = 1 +  countNode(root.left) + countNode(root.right) 
method 3: each time get the height (a function 最左叶子节点高度) of left child tree and right child tree,
* if they are the same, left subtree is complete, return 1 + (2 ^leftHeight -1) +countNodes(root.right)
* if they are not the same (leftHeight >rightHeight) right subtree is complete, return 1 + (2 ^rightHeight -1) +countNodes(root.left)
**method 2中我们求的是左右最深节点的深度，method3中我们求的是左右子树的最左节点的深度
method 4: 循环的时候每次判断左，右子树的高度，如果左子树的高度大于右子树的高度，就往左走，反之往右，同时维护累计的节点数
     
