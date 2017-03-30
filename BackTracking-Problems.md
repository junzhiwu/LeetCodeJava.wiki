### BackTracking general idea     
    ending condition: draw a tree to represent the solution space, check if we reach down to the leaf node
    decision region: searching method and state definition      
    parameter are used to indicate current position and solution set (list)      

### P46. Permutation
_input_: int array num              
_output_: permutation list     
_assumption and constraints_: no duplicates     
_corner case_: null input -> empty list        
_essence_: build and traverse the solution tree, return the list of the leaves nodes                
**method 1**: based on the element for each position O(n!) time and O(n!) space     
the next layer is based on the current layer, additional space is used to save the immediate result      
for each list on the current level, there are (list.len + 1) possible lists on next level, each with a new element (iterated input) added at the position of from 0 to (list.len)th position in the current list. 
**method 2**: based on the position for each element O(n!) time and O(n!) space    
avoid saving all the tempt lists on each level           
**method 3**: improve method 2 by swapping the element in place O(n) time and O(n) space       
avoid using additional tempt list to get the immediate result


### P80. Remove Duplicates from Sorted Array II   
_input_: a sorted integer array  
_output_: the length of array after removing duplciates (duplicates are allowed at most twice)
_corner case_: the array is null (return 0) or the length <= 2 (return the length)

**method 1**: use count to restrain the duplicate number O(n) time  and O(1) space    
if met duplicate (use index pre to store the last number) and count < 2, write to the array, update nums[++pre]   
if met distinct number write to the array and reset count = 1      
after finishing loop, return pre + 1    
**method 2**: use the iterate number and index pre to constrain the duplicate number  O(n) time and O(1) space    
if the pre < 2 or number >(≠) nums[pre - 2], write to the array, nums[pre++] 
after finishing loop, return pre    
