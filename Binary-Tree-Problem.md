- [Check problems](#b1)         
- [Get property of tree or subtree](#b2)
- [Change binary tree problems](#b3)   

      
### idea:  
> top down: 先序遍历树的所有的节点，然后对每一个节点调用判断是否满足题目条件           
traverse the input tree more than once, too many checks        
> bottom up: 后序遍历树的所有子树，然后判断当前节点+左右子树是否满足条件       
**bottom up recursion**:                
i. recursive call for its left/right subtree; if need another parameter, use a helper function           
e.g. sameTree, symmetric,            
ii. return value is used for recursion, update count or max (using a global variable or int[1])           
e.g. pathSum, maxFrequency, maxSum, count or max of the subtree         
iii. recursion with another recursion with result used [difference or condition check(boolean)] in 1st recursion      
e.g. isBalanced, isSubtree,               
   

<a name="b1" />  

## check symmetric, same, subtree                                 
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
stack: each time pollLast the right, left node, then offerLast left.left, right.right, right.left, left.right              
queue: each time pollFirst the left, right node, then offerLast left.left, right.right, left.right, right.left        
deque: enquque and dequeue from two sides         
each time left = pollFirst(), right = pollLast(), then offerFirst left.right, left.left,right.left, right.right                   

### 572. Subtree of Another Tree          
_input_: Given two non-empty binary trees s and t                   
_output_: whether tree t has exactly the same structure and node values with a subtree of s.        
_assumption_:        
A subtree of s is a tree consists of a node in s and all of this node's descendants.           
The tree s could also be considered as a subtree of itself.             
**method 1**: check every subtree if it is t or has a subtree of t                       
```java
if s is null and t is null return true        
if t is null or t is null return false          
return isSame(s,t) || isSubtree(s.left, t) || isSubtree(s.right, t)    
```    
**method2**: (606) Construct preorder traversal String of s and t, check if sStr contains tStr          
i. recursion using boolean variable isLeft        
```java
getPreorder(TreeNode root, boolean isLeft)
if (root == null) {
    if (isLeft) return "lnull";
    else return "rnull";
}
return "#" + root.val + " " + preorder(root.left, true) + " " +preorder(root.right, false);
```
ii. recursion without checking if it's left/right node          
```
getPreorder(TreeNode root, StringBuilder sb)
if (cur == null) {
 sb.append(",#"); 
} else {
   sb.append("," + cur.val);
   serialize(cur.left, res);
   serialize(cur.right, res);
}
```
iii. use iteration using stack         
```java
getPreOrder(TreeNode root) 
StringBuilder sb = new StringBuilder();
Deque<TreeNode> stack = new LinkedList<TreeNode>();
stack.offerFirst(s);
while (!stack.isEmpty()) {
    TreeNode node = stack.pollFirst();
    if (node == null) {
        sb.append(", #"); // Appending # in order to handle same values but not subtree cases
    } else {    
        sb.append("," + node.val);
        stack.offerFirst(node.right);    
        stack.offerFirst(node.left);  
    }
}
return sb.toString();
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

<a name="b2" />    

## get property of the tree or subtree         
subproblems for left and right subtrees            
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
method 2: recursion: dfs，
* base case: the tree is empty: if (root == null) return 0
* recursive call:       
(if one is empty, return minDepth(the other child) + 1)         
given the two subtree depth, if both are not empty, return the smaller one + 1.       
if at least one is empty, return the larger one + 1           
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
### 563. Binary Tree Tilt          
_input_: a binary tree        
_output_: return the tilt of the whole tree.
_note_: The tilt of a tree node is defined as the** absolute difference between the sum of all left subtree node values and the sum of all right subtree node values. Null node has tilt 0.**           
**The tilt of the whole tree is defined as the sum of all nodes' tilt.**            
The sum of node values in any subtree won't exceed the range of 32-bit integer.          
All the tilt values won't exceed the range of 32-bit integer.           
**method 1**: use definition and recursion  O(n ^ 2) time and O(h) = O(n) space      
```java
findTilt(TreeNode root)
if root is null return 0;
return findTilt(root.left) + findTilt(root.right) + Math.abs(sum(root.left) - sum(root.right))
sum(TreeNode root)
if root is null return 0;
return sum(root.left) + sum(root.right) + root.val;
```
**method 2**: dfs tree, for each node update tilt, return subtree summary rooted at that node           
O(n) time and O(h) = O(n) space          
```java
findTilt(TreeNode root)
int[] result = {0};
helper(root, result);
return result[0];

int helper(TreeNode root, int[] result)
if (root == null) return 0;
int leftSubtreeSum = helper(root.left), rightSubtreeSum = helper(root.right);
result[0] += Math.abs(leftSubtreeSum - rightSubtreeSum)
return leftSubtreeSum + rightSubtreeSum + root.val;    
```
### 250. Count Univalue Subtrees            
_input_: a binary tree        
_output_: count the number of uni-value subtrees.        
_note_: A Uni-value subtree means all nodes of the subtree have the same value.            
**method 1**: top down check each node if it is unival (preorder traversal)                  
```java
countUnivalSubtrees(TreeNode root)
if (root == null) return count;
if (isUnival(root, root.val)) count++;
countUnivalSubtrees1(root.left);
countUnivalSubtrees1(root.right);
return count;
isUnival(TreeNode root, int root.val)
if (root == null) return true;
return root.val == val && isUnival(root.left, val) && isUnival(root.right, val);
```
**method 2**: bottom up check (postOrder traversal)        
if left and right subtree are unival, check current node           
i. update count and return isUnival for last recursion           
```java
int[] result = {0};
isUnival(root, 0, result); //initial value can be any number 
return result[0];

boolean isUnival(TreeNode root, int val, int[] result) 
if (root == null) return true;
if (!isUnival(root.left, root.val, result) | !isUnival(root.right, root.val, result)) 
    return false;
result[0]++;
return root.val == val;

boolean isUnival(TreeNode root, int[] result) // another recursion helper function
if (root == null) return true;
int left = root.left == null ? root.val: root.left.val;
int right = root.right == null ? root.val: root.right.val;
boolean leftIsUnival = isUnival(root.left, result);
boolean rightIsUnival = isUnival(root.right, result);
boolean isUnival = (left == root.val && right == root.val) &&
        leftIsUnival && rightIsUnival;
if (isUnival) result[0]++;
return isUnival;
```
**method 3**:iteration using [postOrder traversal](https://github.com/junzhiwu/LeetCodeJava/wiki/Tree-BFS-DFS-Problems#b1) + set[unival subtreeRoot]                         
traverse each node          
if node is leaf node, add node into set           
if node.left/right is null and set.contains(node.right/left) and node.right/left.val = node.val: add node into set                
if node.left and node.right are not null and set contains both child and child.val = node.val: add node into set           
### 508. Most Frequent Subtree Sum           
_input_: the root of a tree          
_output_: find the most frequent subtree sum.         
_note_: The subtree sum of a node is defined as the **sum of all the node values formed by the subtree rooted at that node (including the node itself)**. So what is the most frequent subtree sum value? **If there is a tie, return all the values with the highest frequency in any order.**           
**subproblems**:        
get each subtree sum, calculate frequency of all sums into a hashmap,          
find the maxFrequency and the sums, record them into an array              
**method 1**: during summary of frequency, use variable to record the maxFrequency         
```java
getFreq(root, map)
if root is null return 0;
int leftSubtreeSum = getFreq(root.left, map), rightSubtreeSum = getFreq(root.right, map);
int sum = leftSubtreeSum + rightSubtreeSum + root.val, frequency = map.getOrDefault(sum, 0) + 1;
map.put(sum, frequency);
maxFrequency = Math.max(maxFrequency, frequency)     
return sum;  
// then add all sums with frequency = maxFrequency into a list, then create a new array of length = list.size() 
// write all elements of list into the array and return the array 
```
**method 2**: during recursion, use variable to record the maxFrequency and its count        
```java
getFreq(root, map)
if root is null return 0;
int leftSubtreeSum = getFreq(root.left, map), rightSubtreeSum = getFreq(root.right, map);
int sum = leftSubtreeSum + rightSubtreeSum + root.val, frequency = map.getOrDefault(sum, 0) + 1;
map.put(sum, frequency);
if (maxFrequency == frequency) count++;
else if (maxFrequency > frequency) 
    maxFrequency = frequency;
    count = 1;
return sum;    
// then create a new array of length = count 
// write all sums with frequency = maxFrequency into the array and return the array 
```

### LeetCode 236. Lowest Common Ancestor of a Binary Tree            
_input_: Given a binary tree and two given nodes p and q                   
_output_: the lowest common ancestor (LCA) of two given nodes in the tree.           
**[definition of LCA](https://en.wikipedia.org/wiki/Lowest_common_ancestor)** : The lowest common ancestor is defined between two nodes v and w as the lowest node in T that has both v and w as descendants (where we allow a node to be a descendant of itself).”          
**corner case**: if root is null or root is p or q, return root          
**assume p and q maybe not in the tree**: check if tree contains both p and q         
if the input tree does not contain p or q, return null        
boolean cover(TreeNode root, TreeNode p/q): if root = p return true, if root = null return false         
return cover(root.left, p) || cover(root.right, p)          
**find LCA for two nodes given p and q are both in the tree**:       
**method 1**: check if left and right subtree contains p or q:         
if p and q in different subtrees, return the root, else recursive on that left/right subtree         
**i.use cover function**       
if covers(root.left, p) && covers(root.left,q) return findLCA(root.left, p, q)
if covers(root.right, p) && covers(root.right,q) return findLCA(root.right, p, q)       
return root;           
**ii. use findLCA(root, p, q) recursively**        
leftLCA = findLCA(root.left, p, q), rightLCA = findLCA(root.right, p, q)       
if leftLCA != null and rightLCA != null return root         
return leftLCA = null ? rightLCA : leftLCA           
**method 2**: find the number of targetNodes in each subtree with its root node             
use wrapper class Status(int numOfTargetNode, TreeNode ancestor)            
use helper funciton Status LCAHelper(root, p, q), return  LCAHelper(root, p, q).ancestor                    
```java
if (root == null) return new Status(0, null);  
Status leftResult = LCAHelper(root.left, p, q); 
if (leftResult.numOfTargetNode == 2) return leftResult;
Status rightResult = LCAHelper(root.right, p, q); 
if (rightResult.numOfTargetNode == 2) return rightResult;
int numOfTargetNode = leftResult.numOfTargetNode + rightResult.numOfTargetNode + (root == p ? 1 : 0) + (root == q ? 1 : 0);
return new Status(numOfTargetNode, numOfTargetNode == 2 ? root : null)         
```
**method 3**: trace the path from p to root and path from q to root, find the intersection             
**i. search method**: use DFSstack/DFSrecursion/BFSQueue         
DFS Stack: add the line before adding left/right child into the stack:          
map.put(node.left/right, node)           
DFS Recursion/ BFS using queue to record the level of p and q for iii.b               
use !parent.containsKey(p) || !parent.containsKey(q) as condition to end the dfs search           
**ii. store the parent relation**:          
use map(node, parent) to store the path nodes of two paths           
map.put(root, null) as default          
**iii. check intersection**         
a. use a set:         
store all nodes in path of p to root, check the first duplicate node in path of q to root           
b. get the intersection of two linked lists (implemented using map)           
get the depth of p and q, first traverse the longer list until two lists have the same count of nodes         
traverse two lists at same step until find the same node         
**follow up**:          
### 235. Lowest Common Ancestor of a Binary Search Tree
**another method**: use the comparision between value of traversed node with p and q         
```java
lowestCommonAncestor(root.right,p,q)             
if root is null or p is null or q is null return null    
if (root.val < Math.min(p.val,q.val)) return lowestCommonAncestor(root.right,p,q);
if (root.val > Math.max(p.val,q.val)) return lowestCommonAncestor(root.left,p,q);
return root;
```

### 222. Count Complete Tree Nodes             
In a complete binary tree every level, except possibly the last, is completely filled, and all nodes in the last level are as far left as possible. It can have between 1 and 2h nodes inclusive at the last level h.
_input_: TreeNode root of a tree   _output_: the number of all nodes       
**method 1**: brute force, count all the nodes of a binary tree (dfs: queue/ bfs: stack, recursion)       
not use the property of complete binary tree        
**method 2**: divide and conquer: check leftmost and rightmost path       
find the full subtree get the full subtree and add number: 分别求左右最深节点的深度           
if leftmostPathLen = rightmostPathLen: the subtree is full tree and node count = 1 >>left_height - 1,      
if leftmostPathLen > rightmostPathLen: nodes count = 1 + countNode(root.left) + countNode(root.right)          
**method 3**: 求左右子树的最左节点的深度        
if leftHeight = rightHeight: left subtree is complete, return 1 + (2 ^ leftHeight - 1) + countNodes(root.right)       
if leftHeight > rightHeight: right subtree is complete, return 1 + (2 ^ rightHeight - 1) + countNodes(root.left)       

<a name="b3" />  

## Change binary tree problems          
### 226. Invert Binary Tree         
_input_: root of a binary tree        
_output_: invert the tree and return the root         
**method 1**: recursion O(n) time and O(h) = O(n) space (skewed tree)                        
get the inversion of left and right subtree, swap them         
**trick**: new node to get the inversion, mutable         
**method 2**: iteration O(n) time and O(n) space           
iterate each node and swap its two child: i.dfs using stack  ii. bfs using queue          
n/2 = O(n) leaves stored in queue/stack                  

### 617. Merge Two Binary Trees         
_input_: Given two binary trees       
_output_: merge them into a new binary tree and return the root node      
_assumption_:       
imagine that when you put one of them to cover the other           
some nodes of the two trees are overlapped while the others are not.           
The merge rule is that if two nodes overlap, then sum node values up as the new value of the merged node.          
Otherwise, the NOT null node will be used as the node of new tree.            
**method 1**: recursion, O(m) time and O(m) space             
```java
if t1/t2 is null return t2/t1;
t1.val += t2.val;
t1.left = mergeTrees(t1.left, t2.left);
t1.right = mergeTrees(t1.right, t2.right);
return t1;
```
m is minimum number of nodes from the two given trees.            
The depth of the recursion tree can go up to m in the case of a skewed tree. In average case, depth is O(lgm)          
**method 2**: iteration using dfs (stack) or bfs (queue)          
change on t1, 
```java
if t1 == null return t2           
stack<TreeNode[]> stack          
stack.offerFirst({t1, t2});
while (stack is not empty) {
    TreeNode[] t = stack.pollFirst();
    if (t[1] is null) continue; //if t2 is null continue, no change
    t[0].val += t[1].val;//add t2.val
   //if t1's child is null, t1.child = t2.child, no need to add
    if (t[0].left is null) t[0].left = t[1].left  
    else stack.offerFirst(new TreeNode[]{t[0].left, t[1].left});
    if (t[0].right is null) t[0].right = t[1].right    
    else stack.offerFirst(new TreeNode[]{t[0].right, t[1].right});
}
return t1;
```
