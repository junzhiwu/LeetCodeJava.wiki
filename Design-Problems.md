function: find data structure to efficiently realize function or improve complexity       

### 170. Two Sum III - Data structure design          
_request_: Design and implement a TwoSum class.             
_function_: It should support the following operations: add and find.                   
add - Add the number to an internal data structure.         
find - Find if there exists any pair of numbers which sum is equal to the value.                  
_example_: add(1); add(3); add(5); find(4) -> true; find(7) -> false        
**idea**: The big data test only has the condition that lots of add and few find.       
we need to store and find some items, which may be repeated, so we use hashmap.            
one operation's time complexity is at better O(n) and the other operation's complexity is O(1), no matter add or find. So clearly there's a trade off when solving this problem, prefer quick find or quick add.         
**method 1**: 【two set】 quick add and slow find        
use a set to store the unique number and a set to store the preCalculated all possible sums       
add: iterate the number set, add twoSum of new number with other unique numbers,          
**trick**: for a duplicate number, we can only add 2*num to avoid repeated work.                       
find: check set.contains(value)         
**method 2**: 【hashmap】quick find and slow add          
map<number, count>          
add: if the number is already in the map, increment its count, otherwise put <number, 0>         
find: for each number in the map, check if the complement number is in the map             
**trick**: if the number is duplicate, we also check whether the count >= 2           
**note**: O(1) time to find a key, but no order and no index, iteration need iterator interface, very slow    
**optimize**: maintain a list of unique numbers for iteration in find to avoid iterating the map, still O(n) time                      

### 155. Min Stack         
_reuest_: Design a stack that supports push, pop, top, and retrieving the minimum element in constant time.          
_function_: It should support the following operations:           
push(x) -- Push element x onto stack.          
pop() -- Removes the element on top of the stack.          
top() -- Get the top element.          
getMin() -- Retrieve the minimum element in the stack.          
**method 1**: use one stack, each time iterate the stack to find the min element                         
top, pop, push: O(1) time    getMin: O(n) time           
**improve**: use a heap or binary tree to find the min value O(nlogn) time and O(n) space                
**method 2**: use a variable with two fields or two stacks  O(1) time and O(n) space                 
var[min, element]: each time push a number num, set the var.element = num, var.min = min(num, peek.min)         
getMin(): return peek.min, top return peek.element, pop peek          
two stacks:        
push: element.push(num), minstack.push(min(peek, num))         
pop: minstack.pop(), element.pop()         
peek: element.peek()        
getMin(): minstack.peek()                        
**method 3**: improve method 2                 
element, cacheMinCount[min, count]:         
push a number num: if the number = cacheMinCount.peek.min, cacheMinCount.peek.count++                 
if num < cacheMinCount.peek.min or stack is empty, cacheMinCount.add(new (min, 1))                  
getMin(): return cacheMinCount.peek.min, top return element.peek           
pop: if the element.pop() = cacheMinCount.peek.min, cacheMinCount.peek.count-- (if 0 remove cacheMinCount.peek)                            
two stacks: element, min                
push: element.push(num), if min is empty or num <= min.peek(), minstack.push(num)           
pop:  if element.pop() = min.peek, min.pop()                   
peek: element.peek()        
getMin(): minstack.peek()       
**note**: pop() == peek()不能用于比较， 因为peek函数的返回值并不是int类型，而是一个Object类型，如果我们直接用==来比较的话，那么肯定不会返回true，因为是两个不同的对象，所以我们一定要先将一个转为int型，然后再和另一个进行比较，这样才能用于比较数值     
**method 4**: use a variable min and a stack (not get)                
push: if num <= min, element.push(min), min = num, else stack.push(num)           
pop:  check if stack.pop() = min  update min as stack.pop()(新的栈顶元素）                         
peek: stack.peek()        
getMin(): min                
              
###  225. Implement Stack using Queues        
_request_: implement the following operations of a stack using queues.         
_function_: It should support the following operations:            
push(x) -- Push element x onto stack.            
pop() -- Removes the element on top of the stack.           
top() -- Get the top element.           
empty() -- Return whether the stack is empty.           
_constraints and assumption_:
You must use only standard operations of a queue -- which means only push to back, peek/pop from front, size, and is empty operations are valid.           
Depending on your language, queue may not be supported natively. You may simulate a queue by using a list or deque (double-ended queue), as long as you use only standard operations of a queue.           
You may assume that all operations are valid (for example, no pop or top operations will be called on an empty stack).           
**method 1**: use one queue q1 to store the last number (as top number), q2 to store all other numbers FIFO              
push: if q1 is not empty, move that number to q2, add new number to q1 (O(1) time)                
top: if q1 is not empty return that number, else, add the last number of q2 to q1 and return (O(N) time)       
pop: result = top(), then remove the number in q1         
empty: check if both q1 and q2 are empty          
**method 2**: every time add the new number to the front, use q1 to store the number reversely (use q2 to reorder)       
push: O(n), add all number of q1 to q2, add new number to q1, then add back number of q2 to q1  (O(N) time)       
top: return q1.peek        
pop: return q1.remove()        
empty: return q1.isEmpty()        
**method 3**: improve method 2 using one queue               
push: O(n), add the new number to q1, then move the previous numbers behind the new number           
top: return q1.peek()               
pop: return q1.remove()         
empty: return q1.isEmpty()      
 

### 232. Implement Queue using Stacks                
_request_: Implement the following operations of a queue using stacks.                      
_function_: It should support the following operations:                         
push(x) -- Push element x to the back of queue.             
pop() -- Removes the element from in front of queue.             
peek() -- Get the front element.             
empty() -- Return whether the queue is empty.                        
_constraints and assumption_:       
You must use only standard operations of a stack -- which means only push to top, peek/pop from top, size, and is empty operations are valid.       
Depending on your language, stack may not be supported natively. You may simulate a stack by using a list or deque (double-ended queue), as long as you use only standard operations of a stack.       
You may assume that all operations are valid (for example, no pop or peek operations will be called on an empty queue).        
**method 1**: use one stack s1 to enqueue, s2 to dequeue                                  
push: push element in s1                          
top: pop all elements in s1 to s2, peek element in s2, then pop all elements in s2 back to s1               
pop: pop all elements in s1 to s2, pop element in s2, then pop all elements in s2 back to s1         
empty: check if both q1 and q2 are empty          
**method 2**: improve method 1           
push: push element in s1                          
top: if s2 is empty(), pop all elements in s1 to s2, peek element in s2                        
pop: top(), then pop one element in s2                 
empty: check if both q1 and q2 are empty                  
**method 3**: improve method 2 using one stack (make the stack always store elements as queue)                      
push: O(n), pop all elements in a tmp stack, push the new number, then pop all elements in tmp back to s1 
top: return s1.peekFirst()               
pop: return s1.removeFirst()         
empty: return s1.isEmpty()      
 
### 379. Design Phone Directory
_request_: Design a Phone Directory which supports the following operations:           
_function_: It should support the following operations:                         
get: Provide a number which is not assigned to anyone.           
check: Check if a number is available or not.           
release: Recycle or release a number.           
**note**: we initiate a phone directory containing a total of maxNumber numbers, i.e, 0, 1, ... maxNumber - 1          
initiate only once, if we get a number, it is not available until we release it           
get a number: remove the number in the order we add it into the directory: FIFO (queue)        
check available: check if a number is in the directory (> maxNumebr < 0 are invalid)        
release the number: if the number in [0, maxNumber) and the directory does not contain it, add back       
**trick**: check valid of input number before release and check, use **an variable max** to store maxNumber                     
**method 1**: use a **queue** to realize the FIFO, release and get are O(1), check are O(n)        
**method 2**: use a **queue + set** to improve the check to O(1)
**method 3**: use a **LinkedHashSet** O(1) time       
O(1) time to release, check and get(): iterate (get next, remove it from set and return it)                
**method 4**: use bitSet(maxNumber) to initiate maxNumber clear bit (from 0 to maxNumber - 1)         
use max to store the maxNumber in case of invalid number       
use smallestFreeIndex to store the current smallest index of the free bit (default is 0)        
get: store smallestFreeIndex to return, set the indexed bit and update smallestFreeIndex as nextClearBit(s)          
**trick**: if smallestrFreeIndex == max (all bits are set, means all numbers are removed), return - 1         
check: if the number is valid [0, maxNumber) and is clear (!bitset.get(number)) return true         
release: if the number is not valid or is clear (already in the directory) return         
else bitset.clear(number) and update smallestFreeIndex if smallestFreeIndex > number         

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