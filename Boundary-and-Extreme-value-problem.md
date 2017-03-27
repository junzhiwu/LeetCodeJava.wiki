### P11. Container With Most Water    
_input_:  non-negative integer array, each is a point (i, ai) with vertical lines intersect with x-axis  
_output_: the max volume of container constrained by two end pointer and x-axis.     
_essence_: bucket principle, the volume depends on the shortest line            
**method 1**: brute force O(n^2) time and O(1) space     
use 2 loops, select 2 from n numbers, update the max area when it's larger than the recorded maximum    
**method 2**: two pointers O(n) time and O(1) space     
tricks: from two ends, each time drops and update the shorter line and update the max area when needed    
maxArea = max (maxArea, min(height[left], height[right]) * (right - left)



