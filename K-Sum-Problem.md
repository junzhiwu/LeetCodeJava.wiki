## Ideas:
1. Use additional space to improve time complexity
2. Combine two or more arrays first to reduce the complexity
3. If array is sorted, consider using modified binary search (range)

### P15. 3 Sum
_input_: integer array    
_output_:  unique triplets in the array  
_subproblems_: to remove duplicate (sort the array, then skip duplicate when iterating in one loop     
_essence_: fix one number then solve the two sum problems           
**method 1**: brute force, fix one number then use 2 Sum (select 3 from n) O(n^3) time and O(1) space    
**method 2**: fix one number then use two pointers O(n^2) time and O(1) space     
tricks: if nums[i] > 0  or i is the second to the last index break      
if left pointer met new duplicate or sum < 0, move it one step right      
if right pointer met new duplicate or sum > 0, move it one step left
else add the new valid list to the result 

### P16. 3Sum Closest     
_input_: integer array and a target value   
_output_: the sum of the three integers which is closest to the target.     
_assumption and constraints_: You may assume that each input would have exactly one solution.     
_essence_: maintain a current closest sum, each time update when met a closer sum           
**method 1**: brute force O(n^3) time and O(1) space     
use 3 loops, select 3 from n numbers, update the sum when it's closer to target    
**method 2**: fix one number then use two pointers O(n^2) time and O(1) space     
tricks: we cannot return cloestSum when nums[0] > target, since there may be a closer sum    
if sum < 0, move left index one step right      
if else, move right index one step left
update the cloestSum when met a number with smaller difference


