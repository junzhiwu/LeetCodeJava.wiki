### P20: Valid Parentheses    
_input_: String s     
_output_: whether s is a valid parenthesis      
_essence_: check if a left parenthesis appears before a right parenthesis     
**method 1**: use stack to push when met left parenthesis, else     
if the stack is empty or the current char and last peeked char do not match, return false      
**method 2**: if we met left parenthesis, we push the matched right parenthesis, 
if we met right parenthesis, we check if the stack is empty or the current char and last peeked char are the same   
**implementation**:      
1 use switch to the 3 cases of ()[]{},   
2 use char array to replace stack and use index to simulate the push and pop operation     
  
### P84.  Largest Rectangle in Histogram   
_input_:  non-negative integer array, each is a histogram's bar height   
_output_: the area of largest rectangle in the histogram    
_essence_: find the boundary of the rectangle and update the maximum area    
**note**: when the current height is smaller than the peeked value, we need to update the value      
**method 1**: brute force O(n^2) time and O(n) space     
for each number as a height, search and record the left and right end that constrain all the histogram >= height     
then compute all the areas and get the maximum area      
**method 2**: stack to record the left boundary (index of array)    
if the current height is smaller the last one, we get the right boundary r, we need to compare all the areas with right boundary r and the left boundary (0 if stack is empty or last height), and update the current max area until the stack is empty or the peak height is larger than the current height     
offer the current height

### P42.  Trapping Rain Water   
_input_:  non-negative integer array, each is a brick with height and width of 1 
_output_: the area constrained by the bar that could trap water
_essence_: find the left and right boundary of a container    
**note**: when the current height is larger than the peeked value, we need to update the value      
**method 1**:  stack to record the left boundary (index of array)   
if the current height is larger the last one, we get the right boundary r, we need to calculate the volume     
  if the stack is empty, no left boundary, the volume is 0      
  else: height = min(peekHight, curHeight) - pollLastHeight, width = rightIndex - 1 - leftIndex    
then push the current height into increment the  
