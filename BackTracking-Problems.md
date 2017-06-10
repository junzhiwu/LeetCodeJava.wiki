> recursion is the key in the backtracking programming: we backtrack to find the solution        
```
pick a starting point        
while (problem is not solved)    
     for each path from the starting point 
         if the selected path is safe 
            select it and make recursive call to rest of the problem           
            if recursive calls return true, return true
            else undo the current move 
     if none of the move works out, return false
### BackTracking general idea: solve the problem to find all possible valid cases       
   【brute force】: draw a tree to represent the solution space, use dfs (bfs)iteration to track all the nodes     
    ~ ending condition: check if we reach down to the leaf node     
    ~ unifying the base case is needed at sometimes (p254)    
    ~ decision region: searching method and state definition         
    ~ parameters are used to indicate current position and solution set (list)       
    ~ pruning method: set, string, sort, map    
   【recursion】: helper(input, pos, path, result), find the relation between nth and n+1 th level     
    ~ the primitive parameter state is not stored in recursion      
    ~ while the state of a global variable or a reference variable is stored    
      ~~ if we need to add the current result List<> into result, we need to new ArrayList<>(list) to store the state    

### P46. Permutation
_input_: int array num              
_output_: permutation list     
_assumption and constraints_: no duplicates     
_corner case_: null input -> empty list        
_essence_: build and traverse the solution tree, return the list of the leaves nodes                
**method 1**: based on the element for each position O(n*n!) time and O(n^2) space          
for each list on the current level, there are (list.len + 1) possible lists on next level, each with a new element (iterated input) added at the position of from 0 to (list.len)th position in the current list.     
adding an element results in a new layer, which depends on last layer (additional space needed for the immediate layer)        
**method 2**: based on the position for each element O(n*n!) time and O(n) space      
ending condition: when the temp list has the same size as the input length, we add it into result list      
for each number in the input, if it has not been added into the temp list, we add it and make a recursive call and after the recursion, we remove that number and save position for the next iterated number     
**to improve**: check if added before in list costs O(n) time      
**one improvement**: use boolean array as flag O(n) space        
**method 3**: improve method 2 by swapping the element in place  O(n*n!) time and O(n) space    
parameter: **_pos_** is the position to add number, _**index**_ is the position of number currently iterated   
avoid checking duplicate: after we add a new number, we swap **_pos_** with _**index**_ in the array      
**method 4**: same as method 3  O(n*n!) time and O(n) space     
only when the array is iterated once, we copy the swapped array nums into a temp list and add into the result       
no need to add and remove in the iteration

### P47. Permutation II
_input_: int array num              
_output_: permutation list     
_assumption and constraints_: the array has duplicates     
_corner case_: null input -> empty list        
_essence_: build and traverse the solution tree, return the list of the leaves nodes       
**method 1**: based on the element for each position O(n*n!) time and O(n^2) space          
for each list on the current level, there are (list.len + 1) possible lists on next level, each with a new element (iterated input) added at the position of from 0 to (list.len)th position in the current list.     
adding an element results in a new layer, which depends on last layer (additional space needed for the immediate layer)    
_trick_: use set to avoid duplicate     
**method 2**: based on the position for each element O(n*n!) time and O(n) space      
ending condition: when the temp list has the same size as the input length, we add it into result list      
for each number in the input, if it has not been added into the temp list and not a duplicate, we add it and make a recursive call and after the recursion, we remove that number and save position for the next iterated number     
**check if added before**: use boolean array as flag O(n) space   
**check duplicate value**: first sort the array, then use index to locate value in array        
**method 3**: use set and swapping the element in place  O(n*n!) time and O(n^2) space     
parameter: **_pos_** is the position to add number, _**index**_ is the position of number currently iterated   
avoid checking added before or not: after we add a new number, we swap **_pos_** with _**index**_ in the array    
use set to check if we met a duplicate number    
**method 3**: same as method 3  O(n*n!) time and O(n^2) space     
only when the array is iterated once, we copy the swapped array nums into a temp list and add into the result       
no need to add and remove in the iteration

### P22. Generate Parentheses
_input_: int n (n pairs of parentheses)             
_output_: generate all combinations of well-formed parentheses     
_assumption and constraints_: 1 number of ( >= number of ), 2 numbers <= 2* n, 3 the last parenthese is )      
_corner case_: null input -> empty list        
_essence_: build and traverse the solution tree, return the list of the leaves nodes       
**method 1**: based on the () for each position O(n*n!) time and O(n^2) space          
for each String on the current level, there are (String.len + 1) possible String on next level, each with a () added at the position of from 0 to (String.len)th position in the current list.     
adding an element results in a new layer, which depends on last layer (additional space needed for the immediate layer)    
_trick_: use set to avoid duplicate     
**method 2**: based on the position for each element O(n*n!) time and O(n) space      
brute force: dfs(recursion)         
initial case: there are n ( and n ) left, each time we add a "(" (or ")") at the current position     
check if the constraints are satisfied: NumOf( > 0 && NumOf( < NumOf), if not, return  
check if the end condition (0 ( and 0)) is satisfied, add into the result     
StringBuilder/StringBuffer need to be reset the length after recursive call (since state is stored)     
**method 3**: dfs recursion with pruning, check constraints before next recursive call    
check if the end condition (0 ( and 0)) is satisfied, add into the result     
check if the constraints are satisfied: NumOf( > 0 && NumOf( < NumOf), if so, make recursive call 
 
### P254. Factor Combinations
_input_: int number       
_output_: all possible combinations of its factors     
_assumption and constraints_:  n is always positive; Factors should be greater than 1 and less than n     
_essence_: build and traverse the solution tree, return the list of the leaves nodes                  
**method 1**:  factors are chosen from 2 to number  
basecase: the number is 1, if the factor list is more than one number, add to result     
to avoid duplicate (pruning), we set the startFactor to increase when we recurse further    
unified basecase: add number itself as a factor, but we constrain the list size > 1    
**method 2**:  factors are chosen from 2 to sqrt(number)  
basecase: the number is 1, if the factor list is more than one number, add to result     
to avoid duplicate (pruning), we set the startFactor to increase when we recurse further    
unified basecase: add number itself as a factor, but we constrain the list size > 1     
we prune out the basecase when factor is larger than sqrt(num), which needs to be added back 


### 401 binary watch: 用4digit表示hour, 6digit 表示minute
_input_: int num    
_output_: all possible time using the 10 digits      
**method1**: enumerate all possible minutes and hours with bit of i and num - i (backTracking)          
use two loops to generate the valid time (check if hour <12 and minute < 60) from the minites and hours list      
**method2**: bitset get all possible hours and possible minutes and filter the result by bitcount = num
use two loops to get all possible time, calculate the bit number of (hour << 6 + minute)   
if Integer.bitCount(time) = num, add to result

### 89 Gray Code:
_input_: int num  
_output_: the list of gray code: the continuous number differ in 1 bit      
**method1**: find the rule,    
保留前pow(2,i - 1)位,后pow(2,i - 1)位通过1 << i 与前pow(2,i - 1)位的逆序获得 （反射码）·
each time we copy the list, append (2 ^ i) + the number from reversed list     
**0**,     
**0**1,       
**1**1, **1**0        
**1**10, **1**11, **1**01, **1**00      
result.add(1 >> i + for(num: result.reverse())    
**method2**: accordingto the rule 
 Gi = ((i << 1) ^ i) >> 1 =  i ^ (i >> 1) = i ^ (i / 2) 
gray code each number from 0 to 1 << n      

### 131 Palindrome Partitioning
_input_: String s      
_output_: all possible palindrome substring List<List<String>> list     
**method 1:** backtracking      


