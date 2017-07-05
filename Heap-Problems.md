i. use a heap when all you care about is the largest or smallest elments, without the concern about the support of fast lookup, delete, or search operations for arbitrary elements           
ii. a heap is a good choice for computing the k largest(minHeap) and k smlalest(maxHeap) elements in a collection.       
      
```java
//java 7
PriorityQueue<String> minHeap = new PriorityQueue<>(k, new Comparator<String>(){ // specify a custorm comparator in the heap constructor
    public int compare(String s1, String s2) {
        return Integer.compare(s1.legngth(), s2.length());
    }
});
//java 8
PriorityQueue<ListNode> pq = new PriorityQueue<ListNode>(new Comparator<ListNode>(){
    public int compare(ListNode l1, ListNode l2) {
        return l1.val - l2.val;
    }
});
// key methods: add(), peek() and poll(), the latter two return null whent he heap is empty.
```    
Java7和Java8不太一样，Java8在传入comparator不再需要给定size。          
We can use Queue interface to implement PriorityQueue, can we use List?        
No, just refert to [list，queue and their implementation](https://github.com/junzhiwu/LeetCodeJava/wiki/StackQueueHeapBackground)          
如果对Object Oriented 不熟悉的，是否要再看看继承(Inheritence)和多态(Polymorphism)。                    
那再往深处想一想，Abstract Class 和 Interface 的区别，优缺点呢？              

### 23. Merge k Sorted Lists         
_input_: array of ListNode[lists], each element is a head node of a sorted singly linked list
_output_:  ListNode  newHeader of the merged linked list          
**method 1**: merge all the elements then sort O(knlog(kn)) n is the average size of each list                    
**method 2**. each time merge two list node, O(nk^2) time and O(1) space          
not good especially for the late merge, with one much longer than the other         
**method 3**: iterate the array O(nk^2)time and O(k) space                     
go through k head element among the array and find the minimum element       
update the min node to its next       
**method 4**: divide and conquer O(knlogk) time and O(kn) space                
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
**method 5**: use minHeap O(knlogk) time and O(k) space           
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

### sort a k increasing-decreasing array         
_input_: a array that elements increase up to a certain index then decrease, repeate k times        
_output: the sorted array       
**method 1**: sort the array without taking advantage of k increasing-decreasing property         
O(nlogn) time and O(1) space, n is the size of the input array        
**method 2**: if k is significantly smaller than n, reverse the order of decreasing subarray, then merge         
use a boolean flag to check if the subarray is decreasing or increasing            
subList(int fromIndex, int toIndex)         
Returns a view of the portion of this list between the specified fromIndex, inclusive, and toIndex, exclusive.           
 
### 215. Kth Largest Element in an Array        
_input_: an unsorted array.          
_output_: Find the kth largest element         
**assumption**: Note that it is the kth largest element in the sorted order, not the kth distinct element.         
You may assume k is always valid, 1 ≤ k ≤ array's length, (input is non-empty)
**method 1**: selection sort O(kn) time  and O(1) space                           
repeat k times to find the largest element in the remaining array of size n - i, swap it with nums[i]       
return nums[k - 1]        
**method 2**: sort return the last but kth element O(nlogn) time and O(1) space             
**method 3**: use minHeap(pq) O(nlogk) time       
iterate the array and add each number into the heap, if the heap.size > k, remove the min number       
**method 4**: quick select       
partition the array into two parts (>= pivot) and (< pivot)  
if the partition (> pivot) size = k, return pivot        
if size < k find (k -size) largest for the other partition        
else  find kth largest number in the left partition (size) 

### 414. Third Maximum Number       
_input_: an unsorted array.          
_output_: the third maximum number in this array. If it does not exist, return the maximum number.        
**assumption**: Note that it is the kth largest element in the sorted order, not the kth distinct element.         
The time complexity must be in O(n).         
**method 1**: first sort the array O(nlogn) time and O(1) space                    
if len < 3 return max
iterate from right to left and count the unique number, if count = 3 during iteration return         
after iteration return max       
**method 2**: use priority queue and hashset O(nlogi = n) time and O(1) space       
use minHeap(pq) of size 3 to store ith max numbers, if size > k, pq.remove         
if pq.size < 3 remove element until thre remains one element (largest) return pq.remove (poll)                      
**method 3**: use treeSet O(nlogk) time       
iterate the array and add each number to the treeset, if size > 3, treeset.remove(treeset.first())       
return treeset.size() == 3 ? treeset.first() : treeset.last()        
**method 4**: use 3 variales O(n) time and O(1) space        
max1, max2, max3 (avoid infinity => null)      
if num repeat continue, 
if max1 is null or met a number > num1  update max1 after store max1's original number to max2 after max3 = max2           
else (num < max1) if max2 is null or num > num2: update max2 = num after store max2's original number to max3          
else (num < max2) updae max3         
return max3 = null? max : max3         
**trick**: check is null use ==, not equals          

### 347. Top K Frequent Elements             
_input_:  a non-empty array of integers,        
_output_:  the k most frequent elements.              

### 451. Sort Characters By Frequency              
_input_: a string,        
_output_: sort it in decreasing order based on the frequency of characters.           

