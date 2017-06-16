1.Java7和Java8不太一样，Java8在传入comparator不再需要给定size。              
2、代码中写到了Collections.sort()，和在sort中写匿名类。              
4、Priority Queue 用Queue interface，用List－>LinkedList可以吗，是否要复习总结一下list，queue和它们的implementation?
如果对Object Oriented 不熟悉的，是否要再看看继承(Inheritence)和多态(Polymorphism)。                    
那再往深处想一想，Abstract Class 和 Interface 的区别，优缺点呢？              
### 23. Merge k Sorted Lists         
_input_: array of ListNode[lists], each element is a head node of a sorted singly linked list
_output_:  ListNode  newHeader of the merged linked list          
use minHeap O(nkLogk) time and O(k) space           
each time insert the head node of k lists into the minHeap, if the list is null , skip                   
extract the min node, insert back min.next (not null) into heap            
until the heap is empty         
each time we change a heap value using Log(k) time           
1) A comparator used can be passed to Collections.sort(collect,comparator)           
2) In Java, the heap is implemented as PriorityQueue. The constructor          
PriorityQueue(int initialCapacity, Comparator<? super E> comparator)          
the constructor is initialized with capacity and compare rule.          
3) Java anonymous class is used to simply create and use this comparator           
4) The node inside list could be null          
5) PriorityQueue use poll() method to pop out its first element              
```
PriorityQueue<ListNode> pq = new PriorityQueue<ListNode>(new Comparator<ListNode>(){
    public int compare(ListNode l1, ListNode l2) {
        return l1.val - l2.val;
    }
}

```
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

