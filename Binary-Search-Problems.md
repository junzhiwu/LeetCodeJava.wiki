### 153. Find Minimum in Rotated Sorted Array         
_input_: Suppose an array sorted in ascending order is rotated at some pivot unknown to you beforehand.          
_output_: Find the minimum element.           
_example_:(i.e., 0 1 2 4 5 6 7 might become 4 5 6 7 0 1 2).           
_assumption_: You may assume **no duplicate** exists in the array.           
**method 1**: brute force: iterate the array and return the minimum O(n) time and O(n) space             
**method 2**: binary search -> shrink the range                  
**trick**: first check if the array is rotated or not, if not return the first number          
if nums[mid] > nums[right], left part cannot have min, search right part: left = mid + 1              
else search left part with possibility that nums[mid] is min, so right = mid         

### 154. Find Minimum in Rotated Sorted Array II          
_input_: Suppose an array sorted in ascending order is rotated at some pivot unknown to you beforehand.          
_output_: Find the minimum element.           
_example_:(i.e., 0 1 2 4 5 6 7 might become 4 5 6 7 0 1 2).           
_assumption_: The array may **contain duplicates**.           
**method 1**: brute force: iterate the array and return the minimum O(n) time and O(n) space             
**method 2**: binary search -> shrink the range                  
**trick**: first check if the array is rotated or not, if not return the first number          
if nums[mid] > nums[right], left part cannot has min, search right part: left = mid + 1                     
else if nums[mid] < nums[right] search left part with possibility that nums[mid] is min, so right = mid
else nums[mid] = nums[right] 把最右值向左一位即可继续循环，如果还相同则继续移，直到移到不同值为止            

