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

### P209. Minimum Size Subarray Sum (editing boudary and extreme value)         
### 325. Maximum Size Subarray Sum Equals k         
_input_: an array of integers and an integer k                
_output_:  the maximum length of a subarray that sums to k.                 
_assumption_: If there isn't one, return 0 instead.           
**method 1**: brute force: check sum of every subarray and count those whose sum = k O(n^3) time and O(1) space                           
**improve**: use cumulative sum: O(n^2) time and O(1) space       
**method 2**: use presum array to store sum(nums[0,i]), count cases that sum(nums[0,j] - nums[0,i]) = k       
O(n^2) time and O(n) space        
**method 3**: change input into cumulative sum + hashmap  O(n) time and O(n) space           
map.put(0, -1)    
if (map.containsKey(nums[i] - k)) update max size with i - map.get(nums[i] - k)        
if (!map.containsKey(nums[i]) map.put(nums[i], i) // make left end index as small as possible        
**method 4**:  use variable to avoid changing input, O(n)time and O(n) space                   
use cumulative sum + hashmap to map each sum to the subarray size O(n) time and O(n) space        
only keep the <cumulativesum, smallindex> to get larger length of subarray        
if (sum == k) result = i + 1;      
else if (map.containsKey(sum - k)) result = Math.max(result, i - map.get(sum - k));         
if (!map.containsKey(sum)) map.put(sum, i);        

### 560. Subarray Sum Equals K       
_input_: an array of integers and an integer k                
_output_: the total number of continuous subarrays whose sum equals to k.         
_assumption_:          
The length of the array is in range [1, 20,000].        
The range of numbers in the array is [-1000, 1000] and the range of the integer k is [-1e7, 1e7].               
**method 1**: brute force: check sum of every subarray and count those whose sum = k O(n^3) time and O(1) space                           
**improve**: use cumulative sum: O(n^2) time and O(1) space       
**method 2**: use presum array to store sum(nums[0,i]), count cases that sum(nums[0,j] - nums[0,i]) = k       
O(n^2) time and O(n) space        
**method 3**: use cumulative sum + hashmap to map each sum to the subarray size O(n) time and O(n) space        
map.put(0, 1),      
each time update the cumulative sum: sum += nums[i]       
if k - sum already in the hashmap, udpate the count += map.get(k - sum)    
updaet the count of current sum, map.put(sum, map.getOrDefault(sum, 0) + 1)         

### 523. Continuous Subarray Sum         
_input_: a list of non-negative numbers and a target integer k           
_output_: check if the array has a continuous subarray of size at least 2 that sums up to the multiple of k        
_assumption_:          
The length of the array won't exceed 10,000.       
the sum of all the numbers is in the range of a signed 32-bit integer.               
_corner case_: if k = 0, the sum is 0, check multiples of k num % k == 0 (divisor cannot be 0)                
**method 1**: brute force, check sun of all possible subsets and count those are k's multiples        
sum the subset of nums[i,j] takes O(n) time => O(n^3) time and O(1) space        
**improve**: sum cumulatively to make the subset sum to be O(1) time => O(n^2) time and O(1) space                 
**method 2**: use hashmap O(n) time and O(n) space      
each time record the value of <num[i] mod k, i>, if the value repeats and indices are >1 apart return true         
**method 3**: use **presum** array to record sum(nums[0: i]), sum(nums[i, j]) = sum(nums[0: j]) - sum(nums[0: i])       
O(n^2) time and O(n) space             
```
for (int i = 0; i < nums.length; i++) {
    for (int j = i + 2; j <= nums.length; j++) {
         if ((preSum[j] == preSum[i] && k == 0) || (k != 0 && (preSum[j] - preSum[i]) % k == 0)) 
              return true;
    }
}
```        
**method 4**: dynamic programming [dp]         
      

### 525. Contiguous Array

### 532. K-diff Pairs in an Array        
_input_: an array of integers and an integer k          
_output_: the number of unique k-diff pairs in the array.         
_assumption_:          
a k-diff pair is defined as an integer pair (i, j), where i and j are both numbers in the array and their absolute difference is k.          
The pairs (i, j) and (j, i) count as the same pair.               
_corner case_: if k < 0, return 0        
**method 1**: use two sets, one is to add the unique number, one is to store unique pair (smaller/larger element)          
if set1.contains(k - num) set2.add(Math.min(k - num), num)       
if set1.contains(k + num) set2.add(Math.min(k + num), num)       
**method 2**: use hashmap to store number and its count       
if k = 0, return the number of integers with count >= 2       
if k > 0, return the number of integer having complement (map already makes all elements unique in it)         
**method 3**: sort and use two pointers     
```
sort(nums)     
for (int i = 0, j = 0; i < len; i++) {
    j = Math.max(j, i + 1);
    while (j < len && nums[j] - nums[i] < k) j++;
    if (j < len && nums[j] - nums[i] == k) result++;
    while (i + 1 < len && nums[i] == nums[i + 1]) i++;
}
```    





