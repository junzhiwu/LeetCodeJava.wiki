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
 



