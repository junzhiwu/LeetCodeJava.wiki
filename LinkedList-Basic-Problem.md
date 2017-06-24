[related link 1](http://leetcodesummary.blogspot.com/2013/09/leetcode-linkedlist-i.html),
[2](http://blog.csdn.net/fightforyourdream/article/details/16353519)      
dummy node is to avoid having to check for empty lists         
easy to forget to update next node          
problem of single list, benefit from using slow-faster pointers                  

> bug:    
i. 忘记更新next, 忘记return in recursive method          
ii. 如果用recursion 逆序，void function, if node == null return;         
iii. delete a node, we should get the previous node -> use dummy node: dummy.next = head;不需要考虑head corner case             
iv. 使用dummy node 把代码unify,解决Corner case        
v. recursion: recursive call and termination: first head.next = … return head or head.next         

- [get the property of list](#l1)                      
- [get the specific node in the list](#l2)   
- [reverse and reorder problems](#l3)
- [merge list](#l4)
- [check cycle](#l5)
- [check intersection](#l6)
- [remove problem](#l7)
- [copy list](#l8)
<a name="l1" />    
     
## Get the property of the linked list                     
### get the length of the list        
```    
iteration
while (cur != null) {
    len++;
    cur = cur.next
}
recursion:
return head == null: 0: 1 + getListLength(head.next);        
```
<a name="l2" />     

## Get the specific node of the linked list 
### 19 Remove Nth Node From End of List            
_input_: head of the linked list, integer k             
_output_: head of the linked list after removing the kth node from end of input         
_Assumption_: k is always valid (k > 0 and k < length, do this in one pass.            
_Corner Case_: null input return null            
**Problem to ask**:
* 1. the valid definition for k: k > len or k <= 0 ?            
* 2. size is known?            
**method 1**. Primitive Idea: 2 pass                    
1st pass: count length, 2nd pass reach (len - n - 1) th node and remove nth node            
use dummy node in case of removing the head node          
**improvement**: access nth node from the end in one pass            
**follow up** 真正的局限在哪里-> 从左边开始一次数到 solution: use another pointer start from nth            
**method 2**: the target node is k nodes apart from the end node. one pass                    
use two pointers, one is k nodes apart from the slower point, then move them at the same speed            
print the Nth Node From End of List            
**method 3**: recursion,先到end 节点开始计数，数到n时打印

### find the middle node (middle.next = head of 2nd half list) in a single linked list            
_input_: ListNode head of a single linked list          
_output_: middle node of the linked list                    
_essence_: middle node is the last node of first half in even length list         
_Corner Case_: return null for null or one node input        
**method 1**: get length, then go to the half length position two passes          
**method 2**: slow fast pointers                
```                                                         
       sf                                                         2           3           4
       dummy   1   2    3     4            s     dummy  1         1           2           2
                                           f     dummy  2 2(next is null)    null    4 (next is null)
```    
i. **slow = fast = dummy**, while (**fast != null && fast.next != null**) slow = slow.next, fast = fast.next.next          
**slow = head, fast = head.next**, while (**fast != null && fast.next != null**) slow=slow.next, fast = fast.next.next          
for list of even length after loop: slow -> **middle**, fast -> **last node, next is null**                    
for list of odd length after loop: slow -> **middle**, fast -> null                    
ii. **slow = fast = head**, while (**fast != null and fast.next != null**) slow = slow.next fast = fast.next.next          
for list of even length after loop: slow -> **head of second half**, fast -> **null**                      
for list of odd length after loop: slow -> **head of second half**, fast -> **last node, next is null**                             
iii. **slow = fast = head**, while (**fast.next != null and fast.next.next != null**) slow = slow.next fast = fast.next.next            
for list of even length after loop: slow -> **middle**, **fast.next.next -> null**            
for list of odd length after loop: slow -> **middle**, fast -> **last node, next is null**                    


<a name="l3" />    
     
## reverse and reorder problems                         
### 206 reverse linked list 
_input_:  head node of a single linked list
_output_: reverse the linked list
**Corner Case**: null or one node single linked list return head          
**method 1**. copy each value of the list and new a reversed list O(n) time and O(n) space
**method 2**: in place, directly reverse, in place and one pass
**iterative method** 从第一个节点开始，一个一个翻转 O(n) time and O(1) space
* initialize cur and pre (use three-pointers, pre, head, and next)
* in the while loop
    * only use two updated pre and cur pointers and one local next pointer
        * save the next, reverse the link: cur.next = pre, update cur and pre 
    * keep a dummy node as pre pointer, update cur.next (not null) and pre.next (return)
        * save next = cur.next,  cur.next = next.next (update next),
        * next.next = pre.next (reverse), pre.next = next (update cur)
recursion: 翻转该节点之后的所有节点,将该节点拼接到翻转后的节点上 O(n) time and O(n) space
* base case (end case): null or one node, return the node (new head)
* recursive call  save the current next
    *  get the new head (to return)
    *  reverse 
        *  next.next = head
        *  next.next.next = null //         head.next=nul
* return newHead 
test case: null, 1-> null, 1->2-> null, 1->2->4->null

### print a single list from tail to head          
method 1. use stack: LIFO
method 2. use recursion, when going to the end then print

### 92 Reverse Linked List II         
_input_: head node of a single linked list and two integers m, n         
_output_: head node of the linked list after reversing from position m to n           
**Corner Case**: null or one node single linked list return head         
**Assumption and Constraint**: Given m, n satisfy the following condition: 1 ≤ m ≤ n ≤ length of list.         
subproblesm：find the two boundary nodes of the reverse part，record them as preHead and nextEnd         
dummy.next = head, pre = dummy,经过m-1步到preHead, record 此时的pre 作为preHead, cur = pre.next (第一个点）         
reverse n - m + 1 time then combine it with the two boundary nodes: tail.next = cur, preHead.next = pre
**method 1**.      
use dummy node to find preHead node, pre = preHead(m - 1) and save the first node tail = cur = pre.next               
reverse: save next = cur.next, cur.next = pre, update cur and pre node             
pre node should be initiated as null, or the node before the first node to be reversed (or dummy node)        
combine reversed part to the original two end node: tail.next = cur, preHead.next = pre;        
note that after reverse, the cur is the node of the third part, we connect new last node (tail) to cur              
**method 2**.      
use dummy node to find (m - 1)th node node as pre node, cur = pre.next              
reverse method 2: save next = cur.next, cur.next = next.next, next.next = pre.next, pre.next = next           
pre node should be initiated as the node before the first node to be reversed (or dummy node)            
note that the reverse process update the preHead and new Tail node each time and keep three parts connected                               

### 24. Swap Nodes in Pairs  (reverse nodes in k = 2 groups)
_input_: head node of a single linked list                 
_output_: swap every two adjacent nodes and return its head.         
_Corner Case_: null or one node single linked list return head
_Assumption and Constraint_:       
Your algorithm should use only constant space.                   
You may not modify the values in the list, only nodes itself can be changed.           
思路：  每次找到连续2个nodes to swap, reverse the nodes: 走到 下个待翻转的section的前一个node（dummy node)                    
```
               c  n1 n2                 n2 n1
               d  1  2  3  4  5   =>  d  2  1  3  4  5
                                            c  n1 n2  
```          
**method 1**. **fail**: use two dummy node, d1.next = head, d2.next = head.next, then use d1 to iterate (using next and cur), use d2 to return => bug, first iteration corner case, d1 will result in a loop              
**method 2**: use dummy.next = head,  cur = dummy and two next node variables           
while (连续2个非null): local variable: next1 = cur.next, next2 = cur.next.next                        
**exchange the direction**: next1.next = next2.next,  next2.next = next1            
**update the newHead** cur.next  = next2 **only change dummy.next once**, since we change cur next, dummy not change                     
**update the cursor** point and keep the tail of the swapped front part: cur = next1           
**method 3**: use recursion: repeat operation           
base case: if head = null or head.next = null return head          
recursive call: assume the remaining nodes are swapped and returned, swap the nodes, then return the new head
next = head.next keep the next node                  
head.next = recurFun(next.next) get reversed tail section, connect head to it (swap)       
next.next = head, return next swap next with head         

### 25. Reverse nodes in k-group
_input_: head node of a single linked list                 
_output_: reverse the nodes of a linked list k at a time and return its modified list.                
_Corner Case_: If the number of nodes is not a multiple of k then left-out nodes in the end should remain as it is.
**Assumption and Constraint**          
k is a positive integer and is less than or equal to the length of the linked list.           
If the number of nodes is not a multiple of k then left-out nodes, in the end, should remain as it is.          
You may not alter the values in the nodes, only nodes itself may be changed.         
Only constant memory is allowed.         
Example: Given this linked list: 1->2->3->4->5        
For k = 2, you should return: 2->1->4->3->5        
For k = 3, you should return: 3->2->1->4->5        
思路：每次找到连续k个nodes to swap, reverse the nodes: 走到 下个待翻转的section的前一个node（dummy node)          
**subproblems**：        
i. find sublist to reverse with counter from k to 0, use preHead and nextNode as two outer boudary                            
ii. reverse the sublist using dummy node (to keep the newHead) and local new nodes               
**method 1**. reverse every k nodes, use preHead and nextNode as two outer boudnary nodes                             
preHead = dummy -> 1, 2, ..., k -> nextNode, use counter = k to advance head node to nextNode('s pre)         
i. count = k, each time count--, if count = 0, reverse sublist and reset count = k                
ii. count = 0, each time count++, if count % k = 0, reverse sublist        
reverse the sublist(preHead, nextNode)       
```java
save tail = preHead.next, cur = tail, pre = preHead; // reverse from the first node, new pre as cursor 
while (cur != nextNode){
    ListNode next = cur.next;
    cur.next = pre;
    pre = cur;
    cur = next;
}
preHead.next = pre; //update new preHead
tail.next = nextNode; //connect to nextNode
return tail;
``` 
```java
save tail = preHead.next, cur = tail.next //reverse from the second node,  we will connect tail to the nextNode              
while cur != nextNode: //use preHead.next and next to reverse          
//use preHead.next to avoid changing preHead, remain dummy node int the first reverse        
//update dummy.next = newHead (kth node) after reversing the first sublist     
     ListNode next = cur.next;  //at least two nodes to reverse: next <= nextNode          
     cur.next = preHead.next;  
     preHead.next = cur; //update newHead in the first iteration     
     cur = next;
tail.next = nextNode;    
return tail;              
 ```
method 2. use recursion:         
base case: find the k+1th node, if not found return head       
while (cur != null && count != k) cur = cur.next; count++; (initialize count = 0, cur = head)       
recursive call:
reverse list with k+1 node as head and get the returned new head: cur = reverseKGroup(cur, k)        
if count = k:reverse the current k nodes and connecting the sublist with the last reversed part        
```java
while (count-- > 0) { // reverse k times 
     ListNode next = head.next;
     head.next = cur;
     cur = head;
     head = next; //in kth iteration, head = null
}
head = cur;
```                
return head (if count < k, head not change, if count = k,update head as the newhead(cur)                 


### Reverse Second Half of Linked List (Amazon)
_input_: ListNode head of a single linked list
_output_: newHead of the linked list after reversing the second half        
Assumption            k is non-negative.
Corner Case           null input or one node return head,
example:  Given 2->1->3->4->5->6->7->8 变成 2->1->3->4->8->7->6->5 ；
如果总是为奇数，中间的也要变 5->7->8->6->3->4->2 变成 5->7->8->2->4->3->6,
solution：find and save the previous point of head of second half list, then reverse the second half, append the new head of reversed list to the origin middle point 

143 reorder list
input                   ListNode head           given an single linked list
output                 ListNode                   the linked list after  reverse the nodes of a linked list k .
Corner Case       If the number of nodes is not a multiple of k then left-out nodes in the end should remain as it is.
Assumption and Constraint 
You may not alter the values in the nodes, only nodes itself may be changed.
Only constant memory is allowed. (in place O(1) 原地 前提：可以原地更改输入）
Example: Given this linked list: 1->2->3->4->5
For k = 2, you should return: 2->1->4->3->5
For k = 3, you should return: 3->2->1->4->5
思路：  每次找到sublist to reverse, reverse the sublist: 走到 下个sublist的头部
子问题拆解： 
1： 找到sublist,每隔k个数，有一个sublist,用counter
2: 找到sublist以后 reverse sublist dummy = pre = preHead
     reverse 需要save next, reverse current node, cur.next = pre,  pre = cur, cur = next
     每次reverse需要 范围外两个node, preHead, nextHead
     preHead 用于 reverse中的pre, 同时用于得到尾结点 tail = preHead.next (also original first node)
     nextHead 用于 iteration的terminate 条件（类似null）while (cur !=  nextHead)
                    也用于reverse结束后list的合并 tail.next = nextHead
     返回 tail node，同时作为下个sublist的preHead
     由于preHead.next（tail node) 需要用来合并list, 从tail.next这个node开始reverse
3: 上一个sublist的tail (原来的head）需要作为下一个sublists的preHead
solution: 
method 1. 2 pointers 分别指向两个sublist的头部(区间), dummy node

234  Palindrome Linked List
empty string?  case sensitive? white space is significant? other characters or just alphanumeric characters(letter or digit)?
input: singly linked list, output: whether it is a palindrome
constraint and assumption: do it in O(n) time and O(1) space
corner case:null or one node -> true
question: can we modify the data structure, O(1) space includes the stack space
思路：
1) definition: find the middle point, then use stack or recursion to reverse the first or half list and check if the number is the same O(n) time and O(n) space
2) reverse the first/second half, then compare the two half sublists O(n) time and O(1) space
my solution:
method 01/2: use a stack to reverse the front/second half of the list and compare the second/first half O(n) time and O(n) space (find the head of the second half)
method 1: reverse and clone the list and compare the clone one with the original one O(n) time and O(n) space (reverse with new nodes)
method2/3:(modified list) reverse the first/second half then compare with the first/second half O(n) time and O(1) space  (find the node, reverse in place)
method 4: recursive method O(n) time and O(n) space
*   base case: the middle element
    *  how to be at center: reduce length by 2 each time, when length = 0/1 we are at the center
*  recursive to itself: compare node i to node n- i (rewind the stack)
    *  each call compare its head to returned node, and then passes returned node.next up the stack, if the value do not match, return false
    * how to return node and boolean value: wrapper class    

### 61 rotate list
input                        ListNode head, int k                  head of the linked list
output                      ListNode   newHead               head of the linked list after rotating the list to the right by k places
Assumption            k is non-negative.
Corner Case           null input or one node or  k % len(list) = 0 return head, else rotate
example:  Given 1->2->3->4->5->NULL and k = 2,
return 4->5->1->2->3->NULL.
思路：需要考虑k > len情况，所以需要先计算长度
1. find the nth to the last node, then partition the list into two parts, make the second part the first section 
* k = k mod len,
* 找到链表倒数第k+1个节点作为新链表的tail node,
* 把链表分成两部分，倒数第k个结点为新链表的head node, 重新组合两个链表
2. first reverse all nodes, then reverse the first (k % len)th nodes, then reverse the remaining nodes, then combine them
3. link the tail of the list with the head, make it a cycle. Then count to the rotate point and cut it.
* get the length and the tail node
* iterate  (len - k % len) - 1 times, record result = head.next, set head.next = null (cut the loop) return result


### 86. Partition List           
_input_:  head node of a single linked list            
_output_: partition it such that all nodes < x come before nodes greater than or equal to x and return new head.                      
**Corner Case**: null or one node single linked list return head          
**Assumption and Constraint**: preserve the original relative order of the nodes in each of the two partitions.          
**method 1**. one pass + new Nodes with copied value O(n) time and O(n) space           
create nodes of values <x and >= x into two LinkedLists, then append the smaller list to the larger list          
**method 2**:  improvement: save space: in place, directly change the node's next  O(n) time and O(1) space.          
use 2 dummy nodes and 3 cursor nodes, remember to set null and connect these two partitions          
**method 3**: find the first node F.val >= x, after that node if meet a smaller node, insert before F       
use dummy node and preNode to remain the previous part for inserting        
```java
preToFirstLarge = dummy, dummy.next = head; 
iterate preToFirstLarge until preToFirstLarge.next.val >= x        
preToSmall =  preToFirstLarge;
while (preToSmall.next != null) {
     if (preToSmall.next.val < x) {
         ListNode small = preToSmall.next;
         preToSmall.next = small.next; //for next search < x 
         small.next = preToFirstLarge.next; //add before firstLarge node     
         preToFirstLarge.next = small; //connect sublist before firstLargeNode to small   
         preToFirstLarge = preToFirstLarge; //update preToFirstLarge
      } else {
         preToSmall = preToSmall.next;
      }
}
return dummy.next
```

### 328. odd even linked list         
_input_:  head node of a single linked list          
_output_: head of the linked list after grouping all odd nodes together followed by the even nodes.        
**Assumption**:                  
odd/even is the **node number** and **not the value** in the nodes.            
try to do it in place. The program should run in O(1) space complexity and O(nodes) time complexity.          
The **relative order** inside both the even and odd groups should **remain** as it was in the input.       
The first node is considered **odd**, the second node even and so on ...          
**Corner Case**: null input or one node or two node return head            
**example**:          
Given 1->2->3->4->5->NULL return 1->3->5->2->4->NULL           
**method 1**. partition the nodes into two groups then append them  O(n) time and O(n) space                         
copy values of the list into two lists, append the oddOrder list to the evenOrder list           
**method 2** improve Method 1: in place, directly change the node as next node O(n) time and O(1) space                
use 2 dummy nodes and 3 cursors, remember to set null for 2nd partition, use index/bit to check odd/even order         
i. index == 1 (index ^= 1)      ii. (index++ & 1) == 1                    
**method 3**: not use index to check odd or even order, use one dummy node and 2 cursors         
consider odd and even order nodes are 2 nodes apart for consecutive odd/even nodes                     
```java
if (head = null or head.next = null or head.next.next = null) return head;
oddCur = head, evenCur = evenHead = head.next,
while (evenCur != null and evenCur.next != null)
   odd.next = odd.next.next, odd = odd.next, 
   even.next = even.next.next //(or even.next = (updated)odd.next), even = even.next)
combine odd and even lists, oddCur.next = evenHead
return head        
```

<a name="l4" />    
     
## merge list          
### 21 merge two sorted list  已知两个单链表pHead1 和pHead2 各自有序，把它们合并成一个链表依然有序:
_input_: head node of two sorted singly linked list          
_output_: newHeader of the merged linked list  
**Corner Case** one is null return the other list           
**trick**: use dummy node and cursor node, check null                
**method 1**:. create new node of smaller one,  O(n) time and O(n) space
**method 2**: modify input:  O(n) time and O(1) space   
```
while two lists are both not empty 
    cur.next = smaller list
    smaller list = smaller list.next  
    cur = cur.next    
if one list is not null cur.next = that list
``` 
**method 3**:recursion : O(n) time and O(n) space        
```
if l1 = null return l2, if l2 = null return l1
if l1.val < l2.val 
     l1.next = merge(l1.next, l2)
     return l1
l2.next = merge(l2.next, l1)
     return l2
```
### 23 merge k sorted list 
_input_: array of ListNode[lists], each element is a head node of a sorted singly linked list
_output_:  ListNode  newHeader of the merged linked list  
**method 1**. each time merge two list node, O(k^2n) time and O(kn) space          
not good especially for the late merge, with one much longer than the other         
**method 2**: iterate the array O(nk^2)time and O(k) space                     
go through k head element among the array and find the minimum element       
update the min node to its next       
**method 3**: divide and conquer         
base case: if lists = null, lists.length = 0 return null, if lists.length = 1 return lists[0]        
each time divide the array into two parts        
DC1: l1 = merge(lists[left, mid])  and l2 = merge(lists[mid + 1, right])        
if left = right return lists[left], return mergeTwoList(l1, l2)          
DC2: l1,l2,...ln r1,r2,...rn each time merge l1, r1, l2, r2, ... to first n position: 2n = lists.length
```
while (len > 1) {
    int k = (len + 1) / 2;
    for (int i = 0; i < len / 2; i++) {
       lists[i] = mergeTwoLists(lists[i], lists[i + k]);
    }
    len = k; //shrink size    
}
return lists[0];
```
**method 4**: use minHeap O(nkLogk) time and O(k) space           
each time insert the head node of k lists into the minHeap, if the list is null , skip                   
extract the min node, insert back min.next (not null) into heap            
until the heap is empty         
each time we change a heap value using Log(k) time           
1) A comparator used can be passed to Collections.sort(coll,comparator)           
2) In Java, the heap is implemented as PriorityQueue. The constructor          
PriorityQueue(int initialCapacity, Comparator<? super E> comparator)          
the constructor is initialized with capacity and compare rule.          
3) Java anonymous class is used to simply create and use this comparator           
4) The node inside list could be null          
5) PriorityQueue use poll() method to pop out its first element          
     
  
<a name="l5" />    
     
## Check cycle and find the start node                            
### 141. Linked List Cycle         
_input_: linked list head node,                     
_output_: boolean that whether the linked list has a cycle             
_corner case_: head = null or head.next = null: no cycle                    
_essence_: if there is no cycle, iterating the list will end in null node, otherwise visit a visited node                 when we check visit state/duplicate of a number or object ->use hash table O(n) time and O(n) space         
**method 1**. use hashTable to record the visited node during iteration return if a node already in the table               
**follow up**: do this without extra data structure           
**method 2**. use a slow and fast pointer, advance two steps for fastNode and 1 step for slowNode each time       
if no cycle: fast point will point to null,            
if there is a cycle: fast and slow point will both enter the cycle, the fast point will chase the slow point             
会不会出现fast 和slow point永不相遇的情况1) fast 1 -> slow 2 -> meet 3 2) fast 1 ->  2 -> slow 3 -> 4            
**method 3**. if we can **change the input**, we set every node we visited point to the head node, if we met a pointer whose next is the head node return true, use a pre node to update         
**follow up: find the position where the loop begins**           
**method 1**: use hashSet<node> O(n) space and O(n) time          
if we meet a node already in the set during, return that node, after iterating all nodes, return null                   
**method 2**: get the index of the start node (length difference)        
use slow and fast pointers, if fast = null or fast.next = null return null (no cycle)        
if slow and fast node meet, slow pointer already heads cycleLen nodes, where cycleLen is the size of the loop          
and slow pointers to the position in the cycle is cycleLen - (k % cycleLen),        
Both nodes will be k nodes before the front of the loop. if we set fast point = head, move them at one node per step, the next meeting point is the start point of the loop                          
【 if the Linked List has a cycle, slow and fast pointer will meet at some point.          
when slow pointer enters the loop, after k nodes, fast pointer is in the loop, they are loopSize - k % loopSize nodes away from each other, if fast node moves two nodes for each node slow moves, they move one node closer to each other on each turn, finally they will meet after loopSize - k runs. 】           

<a name="l6" />    
     
## Check intersection                      
### check if two LinedList are intersected assuming no cycle          
**method 1**: iterate two lists and compare the end node: O(n+m) time and O(1) space            
first iterate the first list and record the end node, then iterate the 2nd list and check if the end node equals to the recorded node (use equals means the same reference)           
  
### 160. Intersection of Two Linked Lists                     
_input_: two ListNode head nodes                                 
_output_: the intersection node of the two lists                           
**assumption and constraint**:                   
If the two linked lists have no intersection at all, return null.                   
The linked lists must retain their original structure after the function returns.                   
You may assume there are **no cycles** anywhere in the entire linked structure.                   
Your code should preferably run in O(n) time and use only O(1) memory.                   
**corner case**: if at least one head is null, the intersection node is null                  
**idea**: if two lists intersect at a node, the sublist between node and end are the common part of the two lists                      
**method 1**: iterate the two lists and check duplicate using hashSet       
iterate the first list and store all nodes in the set (no cycle no duplicate in one list)        
iterate the second list if found a node in the set, return that node          
after iteration return null         
**method 2**: get the length of two lists, iterate two lists and check equality         
Get the length of the two lists as lenA and lenB          
Iterate the longer list to align them at the same start point         
Move them together until finding the intersection point, or the end null           
i. iterate two lists, if met same node return that node, otherwise return null after iteration         
ii. iterate two lists, while (curA != curB) head two cursor nodes, return curA.          
if there is an intersection, curA = curB != null, otherwise, they are both null (the end's next node)         
**method 3**: iterate two lists without calculating the length                    
if two lists are of the same length, we just iterate two lists in one pass (n nodes)                   
if two lists are of different length, we iterate two lists in two passes (m + n nodes)                  
```java           
ListNode curA = headA, curB = headB
while (curA != curB) {
      curA = curA == null ? headB : curA.next;
      curB = curB == null ? headA : curB.next;
}
return curA; //if there is an intersection, curA = curB != null, otherwise, they are both null (the end's next node)
```
Floyd 环 可以用来解决很多链表相关的问题，链表环路相关的问题是面试和笔试经常考的。具体可以从如下几个方面出题:
1. 如果判断两个链表是否相交，并找到相交节点
* 方法一，暴力法: 链表 A 与 链表B 中的每个节点都比较，如果有相等的元素则证明有环
* 方法二，只需要判断两个链表的尾节点是否相等就行了，因为相交的链表的尾节点一定相等(@Kee 提供的思路)
* 方法三，使用两个stack， 将两个链表的节点分别存入 stack A 和 stack B，然后分别从 stack A 和 B 的栈顶弹出节点比较，当两个节点的值不相等时，则上一个节点就是相交的节点，也证明了两条链表是相交的
* 方法四，将链表A的节点存入 Set A 中，然后依次遍历 链表B ，判断B的节点是否可以加入 Set A 中（也可以将其存入 Hash 中)
* 方法五， 将链表A和B 的所有节点的 后继节点 存入数组C中，然后求数组C中第一个重复的元素(这其实就是不改变原数组，求重复元素的方案)。
* 方法六，分别求出链表A 和 B 的长度，假设 A 链表比 B 链表长 d 个节点，然后 从 A 链表的表头开始先动 d 次，然后同时移动 A , B的指针，判断节点是否相等。     

<a name="l7" />    
     
## remove problem           
i.已知单链表的头节点pHead和待删除的节点pToBeDeleted，删掉该节点             
_input_: head node of a single linked list and access to the node to be deleted        
_output_: the head of the result list after removing that node       
assumption and constraint: O(1) time-complexity          
corner case:  check if the node’s next is null 
**method 1**. primitive idea: 用dummy node, 遍历找到该节点的前一个节点让节点的前一个节点指向该节点的下一个节点O(n) time         
**method 2**. 链表中的每个节点结构都是一样的，把该节点的下一个节点的数据复制到该节点 然后删除下一个节点。                
exception: the tail node only applicable for method 1，amortized time: O(1)       

### 237. Delete Node in a Linked List       
_input_: access to the node in a singly linked list to be deleted         
_assumption_: the node to be removed is not the tail of the singly linked list         
_corner case_:  check if the node’s next is null          
**method**: 把该节点的下一个节点的数据复制到该节点 然后删除下一个节点     
if node’s next is null, node = null         
else node.val = node.next.val, node.next = node.next.next;

### 203 remove linked list elements           
_input_:   the head of input singly linked list and the target value val           
_output_:  the head of the linked list after removing all elements that have value val.           
_corner case_:  the list is empty: head = null => return null       
**method 1**: use dummy node, just check next node value                   
**method 2**: head recursion:           
remove element for current node's next         
check current node's value, if it is target return head.next, else return the head           
**method 3**: avoid using dummy node, check next node's value since the second node, check head when return          

### 83 remove duplicates from sorted linked list
_input_: the head of the linked list, the target number           
_output_: the head of the linked list after removal of the duplicate value            
_corner case_: if head is null return null           
**method 1**: use hashSet to check duplicate O(n) time and O(n) space                     
**method 2**: use two pointers pre and next, O(n) time and O(1) space             
**method 3**: use one pointer cur O(n) time and O(1) space           
while (cur.next != null)          
check if cur.next.val = cur.val cur.next = cur.next.next         
else cur = cur.next                         
**method 4**: recursion        
base case: if head = null or head.next = null return head (<=1 head)          
recursive call: head.next = f(head.next)         
return head.val == head.next.val? head.next: head;          

### 82 remove duplicates from sorted linked list II          
_input_: the head of the linked list, the target number           
_output_: the head of the linked list after removal of all the nodes with the duplicate value                    
_corner case_: if head is null return null            
**method 1**. use dummy node, and two pointers 【pre and cur】O(n) time and O(1) space                      
pre pointer to trace the last nonduplicate node, cur pointer to iterate the duplicates and get the end node              
if no duplicate found, pre.next = cur: just move pre pointer one step【pre = pre.next】          
if met duplicate and move cur to the end node, remove duplicates 【pre.next = cur.next】         
update cur node: cur = cur.next          
**method 2**.  recursion           
base case: if head = null or head.next = null return head (<=1 head)           
recursive call and termination:           
if cur node has duplicate, iterate to the first node after the duplicate node and return rec(head.next).         
else (cur node is unique) link it to the rec(cur.next) head.next = deleteDuplicates (head.next) and return head                     

<a name="l8" />    

## copy problem                     
8. Copy Linked List
138 Copy List with Random Pointer 
A linked list is given such that each node contains an additional random pointer which could point to any node in the list or null.
input                   single ListNode head,                 old head of the linked list 
output                 RandomListNode   newHead     new head of the deep  copied linked list l
Corner Case      null input return null
question: can we change input?

思路: deep copy:创建额外与之相同的链表
1. Primitive idea: first copy all the nodes with next nodes O(n), second copy all the random nodes
*  use hashMap to map the node to its index, then use the index to get the node
    * find with O(1) time using hash map<RandNode, index>
*  how to find linked nodes in second pass?
    * 以最快的方式建立从上到下（原来的2指向新的2）对应关系, 并以最快的方式找到新创建的点 在second pass
* O(n^2) time: 进行2次扫描， 每次对每个节点扫描一次,查找node O(n) time, 
* O(n) space: 存了每个节点的对应关系，
2.  improvement:  map original node to copied node, avoid traversing index to find the copied node(O(1))
* O(n) time and O(n) space
3.  improvement:  one pass: next pointer 和random pointer 本质没有区别
* map original node to new copied node, map “next” and “random” to new copied node (if not mapped yet)
3.  space complexity improvement
* not use extra space to keep track of the new nodes, associate the original node with its copy node in a single linked list.
* assumption: can change input, or after change then restore the input
solutions:
1.first pass 先copy 所有的node和next pointer , second pass: copy 所有的random pointer, use hash map
* index and copy each node following “next” sequence, map the index to the copy node, second pass use index
* copy each node following “next” sequence, map the origin node to copied node, second pass use node
* copy and map, one pass, map original node, next and random node (if not mapped yet)
2. use pointers instead of using hashMap
* Iterate the original list and duplicate each node. The duplicate of each node follows its original immediately.
* Iterate the new list and assign the random pointer for each duplicated node.
* Restore the original list and extract the duplicated nodes.


### Remove, Reorder, Reverse     
### 138 Copy List with Random Pointer      
input: head node of a single random LinkedList     
output: new head of the deep copied LinkedList        
corner case: return null if the input is null      
**method1**: first pass copy all the nodes with next nodes O(n), second pass copy all the random nodes        
1 use hashMap to map the copied node to its index, then use the index to get the node O(n^2) time and O(n) space      
2 use hashMap to map copied to original node, avoid traversing index to find the copied node O(n)time and space            
**method2**: space complexity improvement      
3 iterate the original list two times, the first pass copy the next node, the second pass copy the random node         
4 use pointers instead of using hashMap: the original node's next node is its copy node in a single linked list.        
copy the random nodes:       
**if the random node is not null**: copyNode.random = node.next.random = node.random.copyNode = node.random.next       
then extract the original list and the copied list (use dummy node)        
* assumption: can change input, or after change then restore the input        
      
### 146 LRU Cache        
Design and implement a data structure for Least Recently Used (LRU) cache. It should support the following operations: get and put.          
get(key) - Get the value (will always be positive) of the key if the key exists in the cache, otherwise return -1.       
put(key, value) - Set or insert the value if the key is not already present. When the cache reached its capacity, it should invalidate the least recently used item before inserting a new item.       
**essence**: 
1 find the value given key: use **hash table<key, node>** to make the time of get() to be O(1)     
2 remove key-value pair: least recently used (use queue -> **LinkedList**)       
3 reorder key-value pair: move the got key-value to the tail of **LinkedList**      
The list of double linked nodes makes the nodes adding/removal/moving operations O(1).       
**method 1**: use double linked list and hash table     
```     
put(k,v): case 1 the key is already in the hash table: update the node's value and move the node to the tail          
          case 2 the key is new: 
              if the size = capacity:  remove the head node  
              add the new node to the tail       
get(k,v): use hash table to get the node
          move the node to the tail of linked list:
          1) remove the node 
          2) add the node to the tail of linked list
```
**method 2**: use LinkedHashMap(initialCapacity, loadFactor, accessOrder)        
In the constructor, set the [access order mode](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedHashMap.html#LinkedHashMap-int-float-boolean-): true for access-order, false for insertion-order         
[Override removeEldestEntry](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedHashMap.html#removeEldestEntry-java.util.Map.Entry-): automatically remove the least recent one when the size of map exceeds the capacity.          



