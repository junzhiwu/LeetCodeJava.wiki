### background knowledge        
Boyer-Moore Majority Vote algorithm,(http://goo.gl/64Nams)        

### P169. Majority Element   
_input_: an integer array of size n     
_output_: the majority element that appears more than ⌊ n/2 ⌋ times.      
_corner case_: the array is null (return 0) or the length <= 2 (return the length)          
**method 1**: sort the array and return the middle element O(nlogn) time  and O(1) space    
**method 2**: use hashMap to count each number and return if its count > n/2  O(n) time and O(m) space    
**method 3**: Linear Time Majority Vote Algorithm O(n) time and O(1) space       
**case1**: meet a number = candidate, increment count by 1      
**case2**: count = 0, set the current number as candidate, and increment count by 1,        
**case3**: meet a number not the same as candidate, decrement count by 1      
**method 4**: Monte Carlo method: O(n) - O(n^2) time and O(1) space     
repeatedly randomly pick an element and see if it is the majority one (probability is higher)        
**method 5**: Bit manipulation: O(n) time and O(1) space           
get the count of each bit appears for all the numbers into a "bitmap"     
reconstruct the majority number using bits appear > len/2 times        

### P229. Majority Element II   
_input_: an integer array of size n     
_output_: the majority element that appears more than ⌊ n/3 ⌋ times.     
idea: <= 2 majority element    
**method 1**: Monte Carlo method O(n) -O(n^2) time and O(1) space     
randomly pick an element and see if it is the majority one (probability is higher)        
**method 2**: Boyer–Moore majority vote algorithm  O(n) time and O(m) space    
use two variable v1, v2 as majority candidate, and c1, c2 to track the count of candidates     
**case1**: meet a number = v1 (v2), increment c1(c2) by 1      
**case2**: c1(c2) = 0, set the current number as c1(c2), and increment v1(v2) by 1,        
**case3**: meet a number not the same as v1(v2), decrement c1(c2) by 1     
**follow up**:      
1 if the majority is defined as a number appears > len/k times, we need to keep k - 1 variables     
2 if the input is sorted, we can iterate in one pass O(n) or binary search k times for range O(k logn)    
majority can be found at index of [n/k, 2n/k, 3n/k ...], use binary search to find the left/right most index      
**method 3**: Divide and Conquer Algorithm O(n) time and O(1) space       
use recursion and quick select, each time choose a pivot and make numbers into 3 parts, < pivot, = pivot, > pivot   
if the array length <= num/3 no need to check (cannot be the majority)     
if count of pivot > num/3, add to result     
the problem size is then reduced and we just need to process samely on left and right partitions
