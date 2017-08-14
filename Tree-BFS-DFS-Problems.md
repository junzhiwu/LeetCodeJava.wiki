- [Traversal Problems](#b1)         
- [Find Problems](#b2)
- [Path/Sum Problems](#b3)         
- [Change Position positions](#b4)   

<a name="b1" />        

## Traversal Problems           
### LeetCode 94. Binary Tree Inorder Traversal        
_input_: a binary tree         
_output_: the inorder traversal of its nodes' values.           
**method 1**: recursion with private result list          
**method 2**: dfs iteration using stack         
i. use wrapper class(node, type)         
type: 0 > first visit, 1 > add        
```java
stack.offerFirst(root);
while (stack.isEmpty()) {
    Pair tmp = stack.pollFirst();
    if (tmp.node == null) continue;
    if (tmp.type == 1) {
        result.add(tmp.node.val);
        continue;
    }
    stack.offerFirst(new Pair(tmp.node.right, 0));
    stack.offerFirst(new Pair(tmp.node, 1));
    stack.offerFirst(new Pair(tmp.node.left, 0));
}
```
ii. use stack<TreeNode>         
从根节点开始，先将根节点压入栈，然后再将其所有左子结点压入栈，然后取出栈顶节点，保存节点值，再将当前指针移到其右子节点上，       
若存在右子节点，则在下次循环时又可将其所有左子结点压入栈中。这样就保证了访问顺序为左-根-右           
```java
Deque<TreeNode> stack 
TreeNode cur = root;
while (cur != null || !stack.isEmpty()) {
    while (cur != null) {
        stack.offerFirst(cur);
        cur = cur.left; // go left
   }
   //go up
   cur = stack.pollFirst();
   result.add(cur.val);
   cur = cur.right; // go right
}
```
**method 3**: Morris Traversal (build a [Threaded binary tree](https://en.wikipedia.org/wiki/Threaded_binary_tree))             
all right child pointers that would normally be null point to the inorder successor of the node (if it exists)          
all left child pointers that would normally be null point to the inorder predecessor of the node.      
将所有为空的右子节点指向中序遍历的下一个节点，这样我们中序遍历完左子结点后，就能顺利的回到其根节点继续遍历了         
```java
if (root == null) return result;
    TreeNode cur = root;
    while (cur != null) //重复以下操作直到当前节点为空
        if (cur.left == null) //当前节点的左孩子为空
            result.add(cur.val); //输出当前节点
            cur = cur.right; //将其右孩子作为当前节点  
        else  //当前节点的左孩子不为空，在当前节点的左子树中找到当前节点在中序遍历下的前驱节点  
            TreeNode pre = cur.left; //  
            while (pre.right != null && pre.right != cur) //寻找中序遍历下二叉树中所有节点的前驱节点】
                pre = pre.right;
            if (pre.right == null) {//前驱节点的右孩子为空，将它的右孩子设置为当前节点
                pre.right = cur; //set null right pointer to the successor
                cur = cur.left; //当前节点更新为当前节点的左孩子
            else  //pre.right = cur 即前驱节点的右孩子为当前节点
                pre.right = null; //reset 将它的右孩子重新设为空（恢复树的形状)
                result.add(cur.val); //左 -> 中 输出当前节点
                cur = cur.right; //中 -> 右 当前节点更新为当前节点的右孩子
return result;
```    
O(n) time: find the predecessor for all nodes costs O(n) time        
intuitionly, the time complexity maybe O(nlgn) because it depends on the tree depth. In a binary tree of n nodes, it has n - 1 edges, the process iterates each edge at most two times, the first pass is to locate a node, the second pass is to find the node's predecessor, thus the time complexity for predecessor is O(n).     
### 173. Binary Search Tree Iterator           
### 501. Find Mode in Binary Search Tree   
### 98. Validate Binary Search Tree      

### 144. Binary Tree Preorder Traversal        
_input_: a binary tree         
_output_: the inorder traversal of its nodes' values.           
**method 1**: recursion with private result list                 
**method 2**: dfs iteration           
i. use a wrraper class(node, type)        
type: 0 > first visit, 1 > add        
```java
stack.offerFirst(root);
while (stack.isEmpty()) {
    Pair tmp = stack.pollFirst();
    if (tmp.node == null) continue;
    if (tmp.type == 1) {
        result.add(tmp.node.val);
        continue;
    }
    stack.offerFirst(new Pair(tmp.node.right, 0));
    stack.offerFirst(new Pair(tmp.node.left, 0));
    stack.offerFirst(new Pair(tmp.node, 1));
}
return result;
```
ii. use stack<TreeNode>       
preOrder: cur -> left ->right, dfs using stack                          
```java
if (root == null) return result;
Deque<TreeNode> stack = new LinkedList<>();
stack.offerFirst(root);
while (!stack.isEmpty()){
    TreeNode node = stack.pollFirst();
    if (node != null) result.add(node.val);
    if (node.right != null) stack.offerFirst(node.right);
    if (node.left != null) stack.offerFirst(node.left);
}
return result;
```
**method 3**: [Morris Traversal](https://github.com/junzhiwu/LeetCodeJava/wiki/Tree-Algorithms) (build a [Threaded binary tree](https://en.wikipedia.org/wiki/Threaded_binary_tree))             
前序遍历与中序遍历相似，不同就在于输出的顺序      
```java
if (root == null) return result;
    TreeNode cur = root;
    while (cur != null) //重复以下操作直到当前节点为空
        if (cur.left == null) //当前节点的左孩子为空
            result.add(cur.val); //输出当前节点
            cur = cur.right; //将其右孩子作为当前节点  
        else  //当前节点的左孩子不为空，在当前节点的左子树中找到当前节点在中序遍历下的前驱节点  
            TreeNode pre = cur.left; //  
            while (pre.right != null && pre.right != cur) //寻找中序遍历下二叉树中所有节点的前驱节点
                pre = pre.right;
            if (pre.right == null) {//前驱节点的右孩子为空，将它的右孩子设置为当前节点
                result.add(cur.val); //输出当前节点【与中序遍历不同地方加入此行】
                pre.right = cur; //set null right pointer to the successor
                cur = cur.left; //当前节点更新为当前节点的左孩子
            else  //pre.right = cur 即前驱节点的右孩子为当前节点
                pre.right = null; //reset 将它的右孩子重新设为空（恢复树的形状)
                //result.add(cur.val); //【与中序遍历不同地方删除此行】输出当前节点
                cur = cur.right; //中 -> 右 当前节点更新为当前节点的右孩子
return result;
```   
### 145. Binary Tree Postorder Traversal        
_input_: a binary tree         
_output_: the inorder traversal of its nodes' values.           
**method 1**: recursion with private result list                 
**method 2**: dfs iteration           
i. use a wrraper class(node, type)        
type: 0 > first visit, 1 > add        
```java
stack.offerFirst(root);
while (stack.isEmpty()) {
    Pair tmp = stack.pollFirst();
    if (tmp.node == null) continue;
    if (tmp.type == 1) {
        result.add(tmp.node.val);
        continue;
    }
    stack.offerFirst(new Pair(tmp.node, 1));
    stack.offerFirst(new Pair(tmp.node.right, 0));
    stack.offerFirst(new Pair(tmp.node.left, 0));
}
return result;
```
ii. use stack<TreeNode>       
postOrder: left->right->cur, if a cur node is popped        
its left and right child nodes are both null         
or its two child nodes are both visited (need a variable to store the last node as its child)           
```java
if (root == null) return result;
Deque<TreeNode> stack = new LinkedList<>();
stack.offerFirst(root);
TreeNode cur = root; 
while (!stack.isEmpty()){
    TreeNode tmp = stack.peekFirst();
    if ((tmp.left == null && tmp.right == null) || (tmp.left == cur || tmp.right == cur)) {//null or visited
    	result.add(tmp.val);
    	cur = stack.pollFirst();
    } else {
    	if (tmp.right != null) stack.offerFirst(tmp.right);
    	if (tmp.left != null) stack.offerFirst(tmp.left);
    }
}
return result;
```
iii. reverse the preorder traversal (stack<TreeNode>) using linkedList.addFirst(node.val)           
**method 3**: [Morris Traversal](https://github.com/junzhiwu/LeetCodeJava/wiki/Tree-Algorithms) (build a [Threaded binary tree](https://en.wikipedia.org/wiki/Threaded_binary_tree))             
后续遍历稍显复杂，需要建立一个临时节点dump，令其左孩子是root。并且还需要一个子过程，就是倒序输出某两个节点之间路径上的各个节点。                 
```java
if (root == null) return result;
    TreeNode dump(0);
    dump.left = root;
    TreeNode cur = dump;
    while (cur != null) //重复以下操作直到当前节点为空
        if (cur.left == null) //当前节点的左孩子为空
            cur = cur.right; //将其右孩子作为当前节点  
        else  //当前节点的左孩子不为空，在当前节点的左子树中找到当前节点在中序遍历下的前驱节点  
            TreeNode pre = cur.left; //  
            while (pre.right != null && pre.right != cur) //寻找中序遍历下二叉树中所有节点的前驱节点】
                pre = pre.right;
            if (pre.right == null) {//前驱节点的右孩子为空，
                pre.right = cur; //将它的右孩子设置为当前节点 set null right pointer to the successor
                cur = cur.left; //当前节点更新为当前节点的左孩子
            else  //pre.right = cur 即前驱节点的右孩子为当前节点
                pre.right = null; //reset 将它的右孩子重新设为空（恢复树的形状)
                reverseAdd(result, cur.left, pre); //倒序输出从当前节点的左孩子到该前驱节点路径上的所有节点
                cur = cur.right; //中 -> 右 当前节点更新为当前节点的右孩子
return result;

//function 2: reverse treeNode from ->  to 
if from == to return;
TreeNode x = from, y = from.right, z;
while (true) {
    z = y.right;
    y.right = x;
    x = y;
    y = z;
    if (x == to) break;
//function3: add the reversed tree nodes from -> to 
reverseAdd(result, from, to); 
reverse(from, to);
TreeNode p = to;
while (true) 
    result.add(p.val);
    if (p == from) break;
    p = p.right
reverse(to, from);
```  

## Level Order Traversal of Binary Tree       
BFS: queue traversal + partition the nodes in the queue into levels (use size, separator char)       
DFS: use helper(root, result, level), applied for problems with info for all levels       
when level = result.size (new list for current level), else append the node to the current level (already has a list for current level)        
 
### 637. Average of Levels in Binary Tree          
### LeetCode 515. Find Largest Value in Each Tree         
_input_: root of a tree, _output_: a list of largest value in each row of a binary tree.      
_corner case_: empty tree -> empty list      
**method 1**: BFS + queue      
each time traverse a level, get the max number and add it into the result list      
**method 2**: DFS + helper function      
each time check the level of the traversed node, if the node is at a new level, add it into the result list,    
else update(set) the ith level value with the current maximum      

### 102/107. Binary Tree Level Order Traversal II                  
**method 1**: BFS + queue + size as separator           
each level get a list of all node values, use size as the boundary for each level                  
**method 2**: DFS + helper function      
each time check the level of the node and add a new list if it's the first time to visit the level     
**reverse the list** for 107, we need to get the reverse of the result in 102      
__method 1__: we can use Collection.reverse(result)                
__method 2__: we can change the first position of a list when we add a new list                
__method 3__: use other data structure (stack)         
__method 4__: use LinkedList as type of result list        
```java
addLevelDfs1(TreeNode root, LinkedList<List<Integer>> result, int level) {
   if (root == null) return;
   if (level == result.size()) result.addFirst(new LinkedList<Integer>());
   result.get(result.size() - 1 - level).add(root.val);
   addLevelDfs (root.left, result, level+1);
   addLevelDfs (root.right, result, level+1);
}
```          
### LeetCode 103. Binary Tree Zigzag Level Order Traversal             
**essence**: level traversal + reverse elements for odd elements         
**reverse method**:      
i. use level = 0, each time level ^= 1, check if level == 1              
ii. use boolean flag: leftToRight = true, each time leftToRight = !leftToRight           
**reverse when adding to result list**                       
**method 1**: BFS + queue + size as separator                               
if (level == 1) linkedlist.addFirst(node.val) else linkedlist.add(node.val); level ^= 1 to switch to even level                 
**method 2**: dfs(root, result, level) or dfs(root, result, level, leftToRight)      
if root = null return; if level = result.size(), result.add(new LinkedList<Integer>())               
if (level = 1 or !leftToRight) result.get(level).add(0, root.val); else result.get(level).add(root.val)               
if root.left/right is not null: dfs(root.left/right, result, level + 1(, !leftToRight))            
**reverse during traversal**   
**method 3**: BFS + deque + size as separator           
node = level == 1 (leftToRight = true) ? deque.pollFirst() : deque.pollLast()
level == 1 or leftToRight = true: deque.offerLast(node.left/right)                     
level == 0 or leftToRight = false: deque.offerFirst(node.left/right)                

### LeetCode 199. Binary Tree Right Side View       
_input_: root of a tree, _output_: the bottom left tree value.       
_corner case_: empty tree -> minimum  Integer      
**method 1**: BFS + queue + size as separator      
each time traverse a level (from left to right), record the last node in each level      
each time traverse a level (from right to left), record the first node in each level         
**method 2**: BFS + deque     
each time before traversing a level (from left to right), record the value of peekLast()           
each time before traversing a level (from right to left), record the value of peekFirst()                
**method 3**: DFS + helper function      
each time check the level of the traversed node, if the node is at a new level, add it into the result list,    
traverse the node from right to left (first insert right child)             

### 105. Construct Binary Tree from Preorder and Inorder Traversal          
_input_: preorder and inorder traversal of a tree, _output_: construct the binary tree.                 
_assumption_: assume that duplicates do not exist in the tree.        
**idea**: first node in preOrder traversal is the root, no duplicate => position of root in inorder traversal           
divide the tree into left and right subtree, recursive call           
**method 1**: divide and conquer => find the root         
```java
basecase: if (preStart > preEnd || inStart > inEnd) return null; 
get the root node: root = new TreeNode(preorder[preStart])                     
get the index of root in inorder array and  count of nodes of left subtree: leftSubTreeSize = indexInOrder - inStart.             	       
half the range of search and recusively find the root of each subtrees                    
root.left = helper(preorder, preStart + 1, preStart + leftSubTreeSize, inorder, instart, indexOfRoot - 1)             
root.right = helper(preorder, preStart + leftSubTreeSize + 1, preEnd, inorder, indexOfRoot + 1, inEnd)     
```
ii. use one index for preOrder          
```java
root.left = buildTree(preorder, indexOfRoot + 1, inorder, inStart, indexInOrder - 1);           
root.right = buildTree(preorder, indexOfRoot + leftSubTreeSize + 1, inorder, indexInOrder + 1, inEnd);           
```  
**method 2**: use hashmap to improve the index search to O(1) time          
add <number, index> of inorder traversal into inMap         
buildTree(preorder, preStart, preEnd, inMap, inStart, inEnd)          

**method 3**: iteration using stack           
```
while (preEnd >= 0)  // each time we iterate in post order from right to left (root, right, left)       
   while the stack is not empty and  we get to the right leaf node (stack.peek = inorder[inEnd])
       update preNode = stack.pop //stack.pollFirst() get the preNode for left child
       inEnd--
   create a newNode using the preorder[preEnd]
   if the preNode is not null 
       set preNode.left = newNode   
   else if the stack is not empty  
       get the peek (last node) as curTop node // for new right child
       set curTop's right = newNode    
   stack.push(newNode)
   preNode = null //default or reset 
   preEnd-- //update preStart
```
### 106. Construct Binary Tree from Inorder and Postorder Traversal                        
_input_: inorder and postorder traversal of a tree, _output_: construct the binary tree.                 
_assumption_: assume that duplicates do not exist in the tree.        
**idea**: last node in postOrder traversal is the root, no duplicate => position of root in inorder traversal           
divide the tree into left and right subtree, recursive call           
**method 1**: divide and conquer => find the root         
```java
basecase: if (preStart > preEnd || inStart > inEnd) return null; 
get the root node: root = new TreeNode(preorder[preStart])                     
get the index of root in inorder array and  count of nodes of left subtree: leftSubTreeSize = indexInOrder - inStart.             	       
half the range of search and recusively find the root of each subtrees                    
root.left = helper(inorder, inStart, indexInOrder - 1, postorder, postStart, postStart + leftSubTreeSize - 1);             
root.right = helper(inorder, indexInOrder + 1, inEnd, postorder, postStart + leftSubTreeSize, postEnd - 1);      
```
ii. use one index for preOrder           
```java        
int rightSubTreeSize = inEnd - indexInOrder;
root.left = buildTree(inorder, inStart, indexInOrder - 1, postorder, indexOfRoot -  rightSubTreeSize - 1);         
root.right = buildTree(inorder, indexInOrder + 1, inEnd, postorder, indexOfRoot - 1);          
```
**method 2**: use hashmap to improve the index search to O(1) time          
add <number, index> of inorder traversal into inMap         
buildTree(inMap, inStart, preEnd, postorder, postStart, postEnd)          
**method 3**: iteration using stack         
```
while (preStart < preorder.length)  // each time we iterate in pre order from left to right (root, left, right)       
   while the stack is not empty and  we get to the left leaf node (stack.peek = inorder[inStart])
       update preNode = stack.pop //stack.pollFirst() get the preNode for right child
       inStart++
   create a newNode using the preorder[preStart]
   if the preNode is not null 
       set preNode.right = newNode   
   else if the stack is not empty  
       get the peek (last node) as curTop node // for new left child
       set curTop's left = newNode    
   stack.push(newNode)
   preNode = null //default or reset 
   preStart++ //update preStart
```
<a name="b2" />        

## Find Problems         
### LeetCode 513. Find Bottom Left Tree Value         
_input_: root of a tree, _output_: the bottom left tree value.       
_corner case_: empty tree -> minimum  Integer      
**method 1**: BFS + queue + size as seperator      
each time traverse a level, update the result as the first node value of the current level        
**method 2**: BFS + queue     
each time traverse the level from right to left, return the last popped node as the result             
**method 3**: DFS + helper function      
for each node, we record the info using a class NodeInfo(depth, leftBottomValue) or array int[2]       
```java
findBottomLeftValue(TreeNode root)
if root is null return Integer.MIN_VALUE;
NodeInfo left = helper(root.left, root.val);
NodeInfo right = helper(root.right, root.val);
return (left.depth >= right.depth) ? left.leftBottomVal: right.leftBottomVal; 

NodeInfo helper (TreeNode, parentValue)   
if node is null return new NodeInfo(0, parentValue)    
get the left/right = helper(node.left/right, node.val)  
return  left.depth >= right.depth? new NodeInfo(left.depth + 1, left.leftBottomVal) : new NodeInfo(right.depth + 1, right.leftBottomVal);        
``` 

   

<a name="b3" />        

## path/sum problem        
### LeetCode 112. Path Sum                
_input_: root of a tree and integer target          
_output_: if the tree has a **root-to-leaf** path that adding up all the values along the path equals the given sum.                              
_corner case_: empty tree -> false           
**method 1**: recursion with itself as function and parameter is the sum - Parentnode.val        
if the node is a leaf node, return sum = node.val           
**method 2**: iterative method (modified inorder traversal)                  
```java
if (root == null) return false;
Deque<TreeNode> stack = new ArrayDeque<TreeNode>();
int tempSum = 0;
TreeNode cur = root, pre = null;
while (cur != null || !stack.isEmpty()) {
    while (cur != null) {
        stack.offerFirst(cur);
        tempSum += cur.val;
        cur = cur.left;
    }
    cur = stack.peekFirst(); //get last not null node
    if (cur.left == null && cur.right == null && tempSum == sum) return true; //if it's a valid leaf node
    if (cur.right != null && cur.right != pre) cur = cur.right; //if right child is not visited (prvious) and not null, go to right
    else {
        pre = stack.pollFirst(); //pop this node, set it as previous node
        tempSum -= cur.val; 
        cur = null; //set as the termination condition for last step
    }
}
return false;
```

### LeetCode 113. Path Sum II      
_input_: root of a tree and integer target           
_output_: list of all **root-to-leaf** paths where each path's sum equals the given sum.               
_corner case_: empty tree -> empty list        
**method 1**: recursion with itself as function         
```
helper(root, sum, result, list) 
     if root == null return       
     list.add(root.val)
     if root is a leaf node and root.val = sum      
          result.add(new ArrayList(list)       
     if root.left is not null, helper(root.left, sum - root.val, result, list)
     if root.right is not null helper(root.right, sum - root.val, result, list)
     list.remove(list.size() - 1)      
```      
**method 2** : iteration using stack        
modify the method 2 in Path Sum 1           
```java
use a list  
if cursor node != null, list.add(cur.val) with tmpSum update: tmpSum += cur.val 
if cursor node is leaf node and tmpSum = sum: result.add(new LinkedList(list)) //mutable   
when backTrack, 
    pre = stack.pollFirst()
    tmpSum -= cur.val
    list.remove(list.size() - 1) 
    cur = null
```   
### 257. Binary Tree Paths        
_input_: a binary tree  TreeNode root               
_output_: return all **root-to-leaf** paths in List<String>.(e.g. ["1->2->5", "1->3"])        
**method 1**: preOrder traversal recursion           
basecase: meet leaf node, add path string to result         
recursive call: preOrderTraversal(root.left), preOrderTraversal(root.right)         
i. using list + stringBuilder         
cur: list.add(root.val) + leafnode basecase(add path order: a-> + 'lastval' or 'firstval' + '-> a')            
left/right: if (root.left/right != null) preOrderTraverse(root.left/right, result, list)
list.remove(list.size() - 1)                    
ii. stringBuilder only        
```java
cur: len = sb.length()       
     leafnode basecase(sb.append(root.val), result.add(sb.toString), sb.delete(len, sb.length());  
     sb.append(root.val + "->");   
left/right: if (root.left/right != null) preOrderTraverse(root.left/right, result, list)
sb.delete(tmp , sb.length());
```
iii. use string without helper function      
```java
List<String> result = new ArrayList<String>();
if (root != null) preOrderTraverse(root, result, "");
return result;
void preOrderTraverse(TreeNode root, List<String> result, String path) 
if (root.left == null && root.right == null) result.add(path + root.val);
if (root.left != null) preOrderTraverse(root.left, result, path + root.val + "->");
if (root.right != null) preOrderTraverse(root.right, result, path + root.val + "->");
```
**method 2**: postorder traversal recursion without helper function               
```java
List<String> result = new LinkedList<>();
if (root == null) return result;
if (root is a leaf) result.add(root.val + "") and return result;
for (String path : binaryTreePaths4(root.left)) result.add(root.val + "->" + path);
for (String path : binaryTreePaths4(root.right)) result.add(root.val + "->" + path);
return result;
```
**method 3** preorder traversal iteration using stack + pre/cur pointer + list        
modify method 2 in 113 PathSum II           

### 298. Binary Tree Longest Consecutive Sequence          
_input_:  binary tree         
_output_: the length of the longest consecutive sequence path.          
_note_: The path refers to any sequence of nodes from some starting node to any node in the tree along the parent-child connections. The longest consecutive path need to be from parent to child (cannot be the reverse).         
**essence**: find path => record the start node/ end node         
longest path size: no need to record the start/end node, just the length up to the current node as end        
check if node.val = parentVal + 1  => record the parent value              
**method 1**: top down preorder traverse path ended at every node, update max (global variable)                         
```java
if root is null return 0;                                 // just helper(root, null, 0) 
helper(root, Integer.MIN_VALUE, 1)                        // return max
return max   
void helper(TreeNode root, int parentVal, int len)        // void helper(TreeNode root, TreeNode parent, int len)
if root is null  update max with current len and return;  // if root is null  return;
if root.val = parentVal + 1 len++                         // if (parent is not null and parent.val + 1 = root.val) len++ 
else max = Math.max(max, len)                            // else len = 1
    len = 1                                              // max = Math.max(len, max)
helper(root.left, root.val, len)                         // helper(root.left, root, len)
helper(root.right, root.val, len)                        // helper(root.right, root.val, len)
```     
**method 2**: not use global variable (share status for multithread)        
return maxLen                           
get curMaxLength of path ended at current node, its left child and right child                  
```java
if root is null return 0;
return helper(root, Integer.MIN_VALUE, 1)  //default parent value of root node is -∞, use parent node: helper(root, null, 0)                                
int helper(TreeNode root, int parentVal, int curLen) // helper(TreeNode root, TreeNode parent, int curLen)
if (root is null) return curLen;                    // if (root is null) return curLen;
if (root.val == parentVal.len + 1) curLen++;        // if (parent != null and root.val == parent.val + 1) curLen++
else curLen = 1;                                    // else curLen = 1;
int left = helper(root.left, root.val, curLen);     // int left = helper(root.left, root, curLen);
int right = helper(root.right, root.val, curLen);   // int right = helper(root.right, root.val, curLen);
return Math.max(Math.max(left, right), curLen);     // return Math.max(Math.max(left, right), curLen);
```
**method 3**: use postorder bottom up           
**trick**: default set leftPathLen(ended at current node) = helper(cur.left) + 1, if not consecutive, reset 1                
return curLen  update maxLen                  
```java
global maxLen = 0;
helper(root);
return maxLen;
int helper(TreeNode root)
if (root == null) return 0;
int leftLen = helper(root.left) + 1; //default maxConsecutive len in left is childLen + 1
int rightLen = helper(root.right) + 1;
if (root.left == null || root.left.val != root.val + 1) leftLen = 1;//if not consecutive, reset as 1
if (root.right == null || root.right.val != root.val + 1) rightLen = 1;
int len = Math.max(leftLen, rightLen);
maxLen = Math.max(len, maxLen);
return len;
```
**method 4**: not use global variable (share status for multithread)        
return both curLen and maxLen, use wrapper class to return          
```java
CurLenWithMaxLen(int curLen, int maxLen)
return helper(root).maxLen;

CurLenWithMaxLen helper(TreeNode root)
if (root == null) return new CurLenWithMaxLen(0, 0);
CurLenWithMaxLen left = helper6(root.left);
CurLenWithMaxLen right = helper6(root.right);
int curLeftLen = (root.left != null && root.left.val == root.val + 1) ? left.curLen + 1: 1;
int curRightLen = (root.right != null && root.right.val == root.val + 1) ? right.curLen + 1: 1;
int curLen = Math.max(curLeftLen, curRightLen);
int maxLen = Math.max(Math.max(left.maxLen, right.maxLen), curLen);
return new CurLenWithMaxLen(curLen, maxLen);
```
### 129. Sum Root to Leaf Numbers         
_input_: root of a tree and integer target, _output_: sum of all paths       
_corner case_: empty tree -> 0      
**method 1**: recursion with helper function and parameter is the result              
```     
if root is null, return 0  //base call        
update the current sum     //recurive call    
if the node is leaf node, return the sum    
return helper(root.left, sum) + helper(root.right, sum)         
```
**method 2**: recursion with two static variablse sum = 0, result = 0 and helper function           
```
if root is null, return           
update the current sum     //recurive call    
if the node is leaf node,  update the result by adding the updated sum                  
helper(root.left, sum)         
helper(root.right, sum)         
sum /= 10    
``` 
**method 3**: store node with its pathSum into a wrapper class NodeWithPathSum(node, pathSum)        
i. preorder traversal using stack; ii. bfs using queue; iii. dfs using stack          
```java
preorder traversal using stack          
stack<NodeWithPathSum> stack, result = 0       
stack.offerFirst(new NodeWithPathSum(root, root.val))      
while (stack is not empty) 
    NodeWithPathSum pair = stack.pollFirst
    if pair.node is a leaf node, result += pair.pathSum       
    if pair.node.right is not null, stack.offerFirst(new Pair(pair.node.right, pair.pathSum * 10 + pair.node.val)  
    if pair.node.left is not null, stack.offerFirst(new Pair(pair.node.left, pair.pathSum * 10 + pair.node.val)      
```

### LeetCode 437. Path Sum III 起点不必是root          
_input_: a binary tree in which each node contains an integer value.            
_output_: the number of paths that sum to a given value.          
_assumption and constraint_: The path does not need to start or end at the root or a leaf, but it must **go downwards (traveling only from parent nodes to child nodes)**.          
The tree has no more than 1,000 nodes and the values are in the range -1,000,000 to 1,000,000.        
**method 1**: modify method in path II: check the sublist of path to a node                    
```java
int helper(root, sum, hasStarted) {
    if root is null return 0;
    if (!hasStarted) return helper(root, sum, true) + helper(root.left, sum, false) + helper(root.right, sum, false)     
    return helper(root.left, sum - root.val, true) + helper(root.right, - root.val, true) + (sum == 0? 1 : 0); 
```
**method 2**: use map<sum, #path with the sum>,        
for each node, we check if sum - target exists in hashmap, count = map.get(target - sum)            
For instance : in one path we have 1,2,-1,-1,2, then the prefix sum will be: 1, 3, 2, 1, 3, target = 2,          
we will have {2}, {1,2,-1}, {2,-1,-1,2} and {2} ways.            
```java
map<sum,count>;  map.put(0,1);
helper(root, target, map, 0)
int helper(root, target, map, curSum)
    if root = null, return 0
    curSum += root.val,     
    int count = map.getOrDefault(curSum - target, 0)
    map.put(curSum, map.getOrDefault(curSum, 0) + 1)
    count += helper(root.left, curSum, target, map) + helper(root.right, curSum, target, map)
    map.put(curSum, map.get(curSum)-1)
    return count  
curSum     curSum      curSum - target     count   1  2  -1  -1  2, 
0            0                               0
1            1              -1               0 
3      map(0:1, 1:1)        1                1
2      0:1, 1:1, 3:1        0                2
1     0:1,1:1,2:1,3:1      -1                2
3     0:1,1:2.2:1,3:1       1                4
```
**method 3**: recursion: #path start from root + #start from root.left + #start from root.right       
```java
pathSum(root, sum)
    base case if root = null return 0
    return  pathSum(root.left, sum) + pathSum(root.right,sum) + pathSumFrom (root, sum)
pathSumFrom(root, sum)
    base case if root = null return 0
    return  (root.val = sum? 1: 0)+ pathSumFrom(root.left,sum - root.val) + pathSumFrom(root.right,sum-root.val) 
```
**method 4**: either the path has not started from a node, or it goes all the way to leaves          
```java
return helper(root, sum, false)
int helper(root, sum, hasStarted) {
    if root is null return 0;
    if (!hasStarted) //if not started, we can start from that root or continue to its child
         return helper(root, sum, true) + helper(root.left, sum, false) + helper(root.right, sum, false);
    //if already start, check if current value is that last remainder and check further path      
    return (sum == root.val? 1 : 0) + helper(root.left, sum - root.val, true) + helper(root.right, sum - root.val, true); 
```
**Follow up**:          
### the max path sum on the subsection of complete path from root to leaf       
_input_: a binary tree in which each node contains an integer value.            
_output_: max path sum.          
_assumption and constraint_: The path does not need to start or end at the root or a leaf, but it **must go downwards (traveling only from parent nodes to child nodes)**.          
**essence**: use a global max, no need to use list to store path,             
pass down value to child instead of look up (not given parent node)          
**trick**: when to update the max, when to return the current result               
recursion: return max of subtree rooted at current node O(n) time and O(1) space             
```java
if root == null return Integer.MIN_VALUE;
int[] max = {Integer.MIN_VALUE}; //use array[1] as a reference to a integer to update  
helper(root, max);
return max[0];

int helper(TreeNode root, int[] max) 
if root == null return 0;
int left = helper(root.left, max), right = helper(root.right, max);
max[0] = Math.max(max[0], Math.max(left, right) + root.val);
return Math.max(left, right) + root.val;
```
**follow up**: max path sum from any node to any node        
### 124. Binary Tree Maximum Path Sum            
_input_: root of a binary tree       
_output_: maximum path sum.                
_corner case_: empty tree -> 0      
**assumption**:  a path is defined as any sequence of nodes from some starting node to any node in the tree along the parent-child connections. The path must contain at least one node and does not need to go through the root.          
**method 1**: recursion with global max or int[] max as a parameter              
computes the maximum path sum with current node as LCA, update maximum if necessary         
returns the maximum sum of the path that can be extended to input node's parent.       
```java
if (root == null) return Integer.MIN_VALUE;
int[] max = {Integer.MIN_VALUE};
helper(root, max);
return max[0];
int helper(TreeNode root, int[] max) 
if root == null return 0;
int left = helper(root.left, max), right = helper(root.right, max); //maxSum of leftpath and right path(pass down) 
left = Math.max(left, 0);//if < 0, return 0, do not need that subtree  
right = Math.max(right, 0);
max[0] = Math.max(max[0], left + right + root.val) //update the current maxSum        
return Math.max(left, right) + root.val; //return the max path 
```
**follow up**:           
### max sum path from leaf node to other leaf node         
**trick**: update when meet a leaf node, return the larger path sum and check null first       
```java
global max = 0;
helper(root);
return max;
int helper(TreeNode root) 
if root == null return 0;
int left = helper(root.left, max), right = helper(root.right);
if (root.left != null && root.right != null) 
    max = Math.max(left + right + root.val, max);
if (root.left == null) return root.val + right;
if (root.right == null) return root.val + left;
return Math.max(left, right) + root.val;
```

### LeetCode 404. Sum of Left Leaves     
_input_: TreeNode root, _output_:  sum of all left leaves in a given binary tree.       
_corner case:_ null input -> return 0     
_essence_: check the left leaf, (left node of the parent node, leaf node: children are both null)     
**method 1**: recursion DFS   
```java
if the node is null return 0      
result = 0
if the node's left child node is not null
    if the node's left child is a leaf node, we add its value to result    
    else result += sumLeftLeaf(node.left)
result += sumLeftLeaf(node.right)
return result
```     
**method 2**: BFS/DFS (use queue or stack)     
if the node.left != null and node.left.left = node.left.right = null, add the value to the result    
iterate the tree                     
**method 3**: improve method1 by avoiding nodes below:                         
if the node.left is a left leaf node, we do not need to add it       
if the node.right is a leaf node, we do not need to add it           

<a name="b4" />        

## Change Problems           
### 114. Flatten Binary Tree to Linked List           
_input_: TreeNode root, _output_: flatten it to a linked list in-place       
_corner case:_ null input -> return   
**method 1**: recursion         
flatten left subtree (left) and right subtree (right), then insert flattened left into right subtree           
set root.right = left, root.left = null,        
traverse to the rightmost leaf node, set its right child as right        
**method 2**: iterative method using pre and cur pointer            
while _cur_ is not null (default is root)                 
case1. if _cur_.left != null, insert _cur_.left subtree to _cur_.right subtree        
use _pre_ to find rightmost leaf node of _cur_.left subtree, set its right child = _cur_.right          
_cur_.right = _cur_.left, _cur_.left = null         
case2. _cur_.left is null: _cur_ = _cur_.right                
**method 3**: preOrder traversal using a stack        
```
push root
while stack is not empty
    pop a node cur, if its left subtree is not null, find its rightmost leaf, set its right as cur.right
    set cur.right = cur.left, cur.left = null
    push new cur.right into the stack if it is not null        
```
**method 4**: preOrder traversal to insert left into right         
```java
if (root == null) return;
Deque<TreeNode> stack = new LinkedList<>();
stack.offerFirst(root);
while (!stack.isEmpty()) {
    TreeNode cur = stack.pollFirst();
    if (cur.right != null) stack.offerFirst(cur.right);
    if (cur.left != null) stack.offerFirst(cur.left);        
    if (!stack.isEmpty()) //
        cur.right = stack.peekFirst();
    cur.left = null;
}
```
### 116. Populating Next Right Pointers in Each Node            
_input_: binary tree          
_output_: Populate each next pointer to point to its next right node. If there is no next right node, the next pointer should be set to NULL.          
_assumption_: Initially, all next pointers are set to NULL.          
_constraints_:           
You may only use constant extra space.           
You may assume that it is a perfect binary tree (ie, all leaves are at the same level, and every parent has two children).           
**method 1**: level order traversal (bfs using queue) O(n) time and space       
use size to split each level: i. record preNode, ii. or check if i < size - 1 to set next = peekLast()         
use null to split each level and as next for last node in each level       
```java
q.offerFirst(root), q.offerFirst(null)
while (true)   
    cur = q.pollLast() 
    if cur != null
        cur.next = q.peekLast();//null for end node in the level, or next null node in the level    
        if (cur.left/right is not null) q.offerFirst(cur.left/right)     
    else 
        if (q is empty) return;
        q.offerFirst(null);
```       
**method 2**: recursion considering 2 cases to connect O(n) time and O(h) space      
base case: if root is null return                        
i. node is a left child, next is parent's right child        
ii. node is a right child, its next is its parent's next's left (check if parent's next != null)           
recursive(root.left) then recursive(root.right) // the order can reverse    
**method 3**: iteration using perfect tree's property           
two variables: levelStart: keep the first node in a level, cur = levelStart to iterate a level           
while (cur != null) iterate each level using next: cur = cur.next                    
levelStart = levelStart.left          
**follow up** no assumption that the binary tree is perfect binary tree             
### 117. Populating Next Right Pointers in Each Node II                   
What if the given tree could be any binary tree? Would your previous solution still work?           
Note: You may only use constant extra space.          
**essence**: some nodes are missing, we need to get the leftmost child of parent's next node 
check if parent's next node is not null and has child          
**method 1**: level order traversal (bfs using queue)  O(n) time and space                
use size to split each level: i. record preNode, ii. or check if i < size - 1 to set next = peekLast()         
use null to split each level and as next for last node in each level       
same as last problem, since we already skip null nodes using stack, the missing nodes does not affect         
**method 2**: recursion + find the next node O(n) time and O(h) space                   
```java
if root is null return
TreeLinkNode next = root.next;     
while (next is not null) 
    if (next.left is not null) //find the next which is parent's next's left child
        next = next.left;
        break;
    if (next.right is not null) //find the next which is parent's next'right child
        next = next.right;
        break;
    next = next.next; //if next has no child, check children of next'next in the same level  
}
//connect next from right to left 
if (root.right is not null) root.right.next = next;
if (root.left is not null) root.left.next = root.right == null ? next : root.right; 
connect(root.right); if right is null we connect left first, we cannot connect it with the 
connect(root.left); 
```
**method 3**: iteration without extra space O(n) time and O(1) space        
i. considering missing nodes, we need to store the parent node to find the leftmost child of its next notnull node         
ii. we store nextLevelHead for next level iteration,         
for current level iteration, we use pre to track last node to connect, cur is to iterate the parent level         
```java
TreeLinkNode nextLevelHead = null, pre = null, cur == root;
while (cur != null) 
    while (cur != null) //iterate parent level and find the leftmost in the child level to connect
        if (cur.left != null) 
            if (pre == null) nextLevelHead = cur.left;
            else pre.next = cur.left;
            pre = cur.left;
        if (cur.right != null)
            if (pre == null) nextLevelHead = cur.right;
            else pre.next = cur.right;
            pre = cur.right;
        cur = cur.next;
    cur = nextLevelHead;//go to next level;
    pre = nextLevelHead = null;
```
### 623. Add One Row to Tree          
_input_: the root of a binary tree, then value v and depth d         
_output_: add a row of nodes with value v at the given depth d. The root node is at depth 1.
**note**:
**The adding rule**:        
given a positive integer depth d, for **each NOT null tree nodes N in depth d-1, create two tree nodes with value v as N's left subtree root and right subtree root**. And **N's original left subtree should be the left subtree of the new left subtree root, its original right subtree should be the right subtree of the new right subtree root.**          
**If depth d is 1** that means there is no depth d-1 at all, then **create a tree node with value v as the new root of the whole original tree, and the original tree is the new root's left subtree.**          
**method 1**: BFS level order traversal to the d - 1 level            
**method 2**: DFS using stack<NodeWithDepth(node, depth)>         
**trick**: add all nodes into stack, if meet a null node, continue, root is at depth 1                    
**method 3**: DFS recursion using helper function          
```java
addOneRow(root, v, d)
if d = 1, newRoot(v), newRoot.left = root, return root 
dfs(root, v, d, 1) //d > 1, root is at 1st depth     
return root 
void dfs(TreeNode root, int v, int d, int level)     
if node is null return 
if level = d - 1
    oldLeft = root.left;
    node.left = new TreeNode(v)
    node.left.left = oldLeft
    oldRight = root.right;
    node.right = new TreeNode(v)
    node.right.right = oldRight
else 
    dfs(root.left, v, d, level + 1)
    dfs(root.right, v, d, level + 1)
```
**method 4**: dfs recursion changing d, add new left using d = 1 and new right using d = 2        
```java
addOneRow(root, v, d)
if (d == 0 or d == 1) {
    TreeNode newroot = new TreeNode(v);
    newroot.left = d == 1 ? root : null;
    newroot.right = d == 0 ? root : null;
    return newroot;
}
if (root != null && d >= 2) {
    root.left  = addOneRow(root.left,  v, d > 2 ? d - 1 : 1); //d = 2, the next recursion d = 1 for left 
    root.right = addOneRow(root.right, v, d > 2 ? d - 1 : 0); //d = 2, the next recursion d = 0 for right
}
return root;
```