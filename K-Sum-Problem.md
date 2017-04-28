> **step1**: verify the variables: what if the nums is null or empty, one element or no solution found?     
  will we return indices are 0-based or 1-based? does the sequence care? i < j for [i,j]      
  verify the constraints: is the array is sorted?     
  **setp2**: my solutions (we cannot sort the array, which will destroy the index)        
  _simplest method_: brute force O(n^2) time and O(1) space                   
     use two for-loops, select two indices from n, then check if the corresponding sum is the target        
  _if sorted_, use two pointers, begin and end position to shrink the range O(1) space, O(n) time       
  _if not sorted_, a better solution: O(n) time and O(n) space        
     use hash map, key: number -> value: indices, scan twice/once 

## Ideas:
1. Use additional space to improve time complexity
2. Combine two or more arrays first to reduce the complexity
3. If array is sorted, consider using modified binary search (range)

### P15. 3 Sum
_input_: integer array    
_output_:  unique triplets in the array  
_subproblems_: to remove duplicate (sort the array, then skip duplicate when iterating in one loop     
_essence_: fix one number then solve the two sum problems           
**method 1**: brute force, select 3 from n numbers, O(n^3) time and O(1) space    
**method 2**: sort the array, fix one number then use two pointers O(n^2) time and O(1) space     
tricks: if nums[i] > 0  or i is the second to the last index break      
if left pointer met new duplicate or sum < 0, move it one step right      
if right pointer met new duplicate or sum > 0, move it one step left
else add the new valid list to the result       
similar questions: 
LeetCode 1. Two Sum (brute force, if sorted, use bianry search or two pointers, else hash table)     


### P16. 3Sum Closest     
_input_: integer array and a target value   
_output_: the sum of the three integers which is closest to the target.     
_assumption and constraints_: You may assume that each input would have exactly one solution.     
_essence_: maintain a current closest sum, each time update when met a closer sum           
**method 1**: brute force O(n^3) time and O(1) space     
use 3 loops, select 3 from n numbers, update the sum when it's closer to target    
**method 2**: sort the array, fix one number then use two pointers O(n^2) time and O(1) space     
tricks: we cannot return cloestSum when nums[0] > target, since there may be a closer sum    
if sum < 0, move left index one step right      
if else, move right index one step left
update the cloestSum when met a number with smaller difference

### P259. 3Sum Smaller     
_input_: integer array and a target value   
_output_: the number of the index triplets with sum < target        
**method 1**: brute force O(n^3) time and O(1) space     
use 3 loops, select 3 from n numbers, increment the count when the sum is smaller than target    
**method 2**: sort the array, fix one number then use two pointers O(n^2) time and O(1) space     
trick: if triple (i,left, right) is valid, all the triples (i,left, m) with left < m < right are also valid 
if found left and right satisfying (i, left, right), count += right - left, increase left by 1    
else right is large, decrease right by 1



