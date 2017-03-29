### P84.  Largest Rectangle in Histogram   
_input_:  non-negative integer array, each is a histogram's bar height   
_output_: the area of largest rectangle in the histogram    
_essence_: find the boundary of the rectangle and update the maximum area            
**method 1**: brute force O(n^2) time and O(n) space     
for each number as a height, search and record the left and right end that constrain all the histogram >= height     
then compute all the areas and get the maximum area      
**method 2**: stack to record the left boundary (index of array)    
if the current height is smaller the last one, we get the right boundary r, we need to compare all the areas with right boundary r and the left boundary (0 if stack is empty or last height), and update the current max area until the stack is empty or the peak height is larger than the current height     
offer the current height
