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


