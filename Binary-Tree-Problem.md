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
     
