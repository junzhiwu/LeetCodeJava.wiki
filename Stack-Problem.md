### P84.  Largest Rectangle in Histogram   
_input_:  non-negative integer array, each is a histogram's bar height   
_output_: the area of largest rectangle in the histogram    
_essence_: find the boundary of the rectangle and update the maximum area            
**method 1**: brute force O(n^2) time and O(1) space     
use 2 loops, select 2 from n numbers, update the max area when it's larger than the recorded maximum    
**method 2**:      
tricks: from two ends, each time drops and update the shorter line and update the max area when needed    
maxArea = max (maxArea, min(height[left], height[right]) * (right - left)