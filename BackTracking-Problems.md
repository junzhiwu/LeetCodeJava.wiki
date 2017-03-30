### BackTracking general idea     
    ending condition: draw a tree to represent the solution space, check if we reach down to the leaf node
    unified base case is needed sometimes (p254)
    decision region: searching method and state definition      
    parameters are used to indicate current position and solution set (list)       
    pruning method: set, string, sort, map    
    helper(input, pos, path, result)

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
**method 1**: based on the position for each element O(n*n!) time and O(n) space      
ending condition: when the temp list has the same size as the input length, we add it into result list      
for each number in the input, if it has not been added into the temp list and not a duplicate, we add it and make a recursive call and after the recursion, we remove that number and save position for the next iterated number     
**check if added before**: use boolean array as flag O(n) space   
**check duplicate value**: first sort the array, then use index to locate value in array        
**method 2**: use set and swapping the element in place  O(n*n!) time and O(n^2) space     
parameter: **_pos_** is the position to add number, _**index**_ is the position of number currently iterated   
avoid checking added before or not: after we add a new number, we swap **_pos_** with _**index**_ in the array    
use set to check if we met a duplicate number    
**method 3**: same as method 3  O(n*n!) time and O(n^2) space     
only when the array is iterated once, we copy the swapped array nums into a temp list and add into the result       
no need to add and remove in the iteration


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
