## problems to ask before solving it
Is the array sorted? 

## ideas:
1. reorder the array, then count and write, swap, use two pointers at two ends to "shrink" the array 

### P442. Find All Duplicates in an Array    
_input_: array with 1 <= number <= size, all the elements appear once or twice    
_output_: the number that appears twice  
_essence_: record the count, use the restriction that all number <= size, use number - 1 as index    
**method 1**: use an additional hash table to store the count of number O(n) time and O(n) space    
**method 2**: iterate the array, and change the visited number indexed value  O(n) time and O(1) space     
we still need to get the original value back, the function should be reversible (negative operation then get absolute value, add size then mod)    
note the index is 0 based, we need to +/- 1 to get the value/index (before mod operation)   
**method 3**: rearrange the array to make arr[arr[i]-1] = arr[i] then record the number that doesn't match index O(n) time and O(1) space   
swap arr[i] with arr[arr[i]-1] until arr[arr[i]-1] = arr[i]    
if arr[i] = i + 1,  arr[arr[i]-1] = arr[i + 1 - 1] = arr[i] 

### P287. Find All Duplicates in an Array   
_input_: an integer array where each integer is between 1 and n (inclusive)  
_output_: at least one duplicate number must exist  
_assumption and constraints_: 
* you must not modify the array (assume the array is read-only) (cannot sort)
* use only constant, O(1) extra space and better than O(n^2) time
* there is only one duplicate number in the array, but it could be repeated more than once

**method 1**: brute force: O(n^2) time  
use two loops, outer loop fix nums[i], the other one iterate number in A[i + 1]..A[n]   
**method 2**: binary search O(nlogn) time (from 1 to nums.length - 1)    
each time choose the half with more numbers partitioned by the current middle number value.     
**method 3**: Floyd’s cycle-finding algorithm. O(n) time  https://en.wikipedia.org/wiki/Cycle_detection  
Use two indices slow and fast. If nums[slow] = nums[fast] they meet in a circle, the duplicate number must be the entry point of the circle when visiting the array from nums[0]. Then we just need to find the entry point.

### P41. First Missing Positive   
_input_: an unsorted integer array (may contain non positive number) 
_output_: the first missing positive integer
_assumption and constraints_: 
* use only constant, O(1) extra space and O(n) time
* the max number is nums.length + 1 (when all positive from 1 to nums.length)

**method 1**: brute force: use two loops, outer loop fix index i, the inner loop search i in array O(n^2) time  and O(1) space  
**method 2**: sort the array and binary search  O(nlogn) time and and O(1) space    
from 1 to nums.length，binary search the number if not found, return that number     
after loop, return max    
**method 3**: rearrange the array to make arr[arr[i]-1] = arr[i] then record the number that doesn't match index 
O(n) time and O(1) space    
swap arr[i] with arr[arr[i]-1] until arr[arr[i]-1] = arr[i]    
if arr[i] = i + 1,  arr[arr[i]-1] = arr[i + 1 - 1] = arr[i] 