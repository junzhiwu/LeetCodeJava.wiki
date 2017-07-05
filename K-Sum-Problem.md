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

### 1 Two Sum (unsorted)         
_input_: an array of integers          
_output_: whether there are  two numbers whose sum is a specific target                 
**verify the variable**:           
is the input null/empty? sorted array, unique number?                    
**verify the assumption and condition**  no order for returned indices(0 based)                         
**method 1**: 2 nested loops: select two number and check if sum = target? O(n^2) time and O(1) space       
**method 2**: improved way: sort the array        
use binary search the complimentary number or two pointers shrink the range  O(nlogn) time and O(1/n) space,         
**method 3**: improved: use hash set record and check the complimentary number O(n) time and O(n) space 1/2 passes         
**follow up**: return the indices of the two numbers such that they add up to a specific target         
**verify the variables**:         
what if the input array is null or empty, one element or no solution found?          
Are return indices 0-based or 1-based? does the sequence care? i < j for [i,j]          
**verify the constraints**: is the array is sorted? return indices, we cannot change input (sort)                    
**method 1**: simplest method: use two for-loops O(n^2) time and O(1) space               
select two indices from n, then check if the corresponding sum is the target           
**method 2**: better way, use hash map store the numbers that are iterated        
<K, V> -> <#, indice>, scan twice (skip the same indices)                        
**method 3**: improved way: one pass O(n) time and O(n) space            

### 167. Two Sum II - Input array is sorted         
_input_: int array       
_output_: indices of the two numbers such that they add up to the target                     
_assumption_: sorted in ascending order                      
_constraint_: return index 1 < index 2, both are 1 based          
**method 1**: we can still use the above methods O(n) time and O(n) space, but we didn’t use the sorted condition         
note: index 1 < index2, if we use hashmap in two pass, we return {i + 1, map.get(target - nums[i]) + 1}          
if we use hashmap in one pass, we return {map.get(target - nums[i]) + 1, i + 1}               
**method 2**: iterate number and binary search its compliment O(nlogn) time and O(1) space          
**method 3**: use two pointers at two ends O(n) time and O(1) space                       
compare the sum of numbers two ends with the target and move one pointer             

### 15. 3 Sum
_input_: integer array    
_output_:  unique triplets in the array  
_subproblems_: remove duplicate (sort the array, skip duplicate when iterating in one loop or adding to result           
_essence_: fix one number then solve the two sum problems            
**method 1**: sort the array then use brute force 3 loops, O(n^4) time and O(1) space        
each time when found a valid triple, we check if result list contains the triple         
**method 2**: sort the array, skip duplicate when iterating      
if i == len - 2 || nums[i] > 0 break        
if i > 0 and nums[i] =  nums[i - 1] continue         
if j > i + 1 and nums[j] =  nums[j - 1] continue         
if k > j + 1 and nums[k] =  nums[k - 1] continue         
**method 3**: sort the array, fix one number then use two pointers O(n^2) time and O(1) space     
tricks: if nums[i] > 0  or i is the second to the last index break         
if i > 0 and nums[i] =  nums[i - 1] continue        
if left pointer (i + 1) met new duplicate or sum < 0, move it one step right      
if right pointer (len - 1) met new duplicate or sum > 0, move it one step left
else add the new valid list to the result                        

### P16. 3Sum Closest     
_input_: integer array and a target value   
_output_: the sum of the three integers which is closest to the target.     
_assumption and constraints_: You may assume that each input would have exactly one solution.     
_essence_: maintain a current closest sum, each time update when met a closer sum           
**method 1**: brute force O(n^3) time and O(1) space     
use 3 loops, select 3 from n numbers, update the sum when it's closer to target    
**method 2**: sort the array and use two pointers O(n^2) time and O(1) space        
iterate the array, for each number use two pointers to iterate the rest of the array         
tricks: we cannot return cloestSum when nums[0] > target, since there may be a closer sum         
newTarget = target - nums[i], left = i + 1, right = len - 1                
_**update closestSum method 1**_         
```
sum = nums[left] + nums[right]         
if sum < newTarget left++
else right--,         
if abs(sum - newTarget) < minDiff
   closesSum = sum + nums[i]      
   minDiff = abs(sum - newTarget) 
```
_**update closestSum method 2**_
```
while (left < right) 
    if nums[left] + nums[right] = newTarget: return target 
    else if nums[left] + nums[right] < newTarget:
        while (left < right and nums[left] + nums[right] < newTarget) left++
        if (abs(nums[left - 1] + nums[right] - newTarget) < Math.abs(closest - target) closest = nums[i] + nums[left - 1] + nums[right];
    else 
        while (left < right and nums[left] + nums[right] > newTarget) right--
        if (abs(nums[left] + nums[right + 1] - newTarget) < Math.abs(closest - target) closest = nums[i] + nums[left] + nums[right + 1];         
```     
**method 3**: improve method 2 by skipping invalid numbers                             
find the closest smaller sum < target and update the begin index                 
find the closest larger sum < target and update the end index       
use two pointers to shrink the range       
```
while (begin < end and nums[begin] < target / 3 and minDiff > 0) {
    left =  begin + 1, right = end 
    while (left < right and minDiff > 0)
        tmpSum = nums[begin] + nums[left] + nums[right]
        if tmpSum > target left++
        else right--
        if (abs(tmpSum - target) < minDiff) 
            cloestSum = tmpSum
            minDiff = abs(tmpSum - target)
     begin++
```
### P259. 3Sum Smaller     
_input_: integer array and a target value   
_output_: the number of the **index** triplets with sum < target        
_constraints_: index triplets i, j, k with 0 <= i < j < k < n that nums[i] + nums[j] + nums[k] < target         
_assumption_: the numbers can be duplicate       
**method 1**: brute force nested 3 loops O(n^3) time and O(1) space     
check the sum of all triplets and if the sum < target, increment result by 1                        
**method 2**: sort the array, fix one number then use two pointers O(n^2) time and O(1) space     
trick: if triple (i, left, right) is valid, all the triples (i, left, [left + 1, right]) are also valid 
if nums[i] + nums[left] + nums[right] < sum: count += right - left, left++         
else right is large, right--              
   
### 18. 4Sum        
_input_: an array S of n integers and target                
_output_: all unique quadruplets in the array which gives the sum of target.        
_constraints_:         
elements a, b, c, and d in S such that a + b + c + d = target                     
The solution set must not contain duplicate quadruplets.         
**trick**: sort the array first to avoid permutation of duplicates     
**method 1**: brute force nested 4 loops O(n^4) time and O(n^4) space     
check the sum of all quadruplets and if the sum = target, check duplicate using hashSet                               
**method 2**: improve method 1 by skipping duplicate during iteration O(n^4) time and O(1) space            
if i == len - 2 || nums[i] > target / 4  break    
if i > 0 and nums[i] =  nums[i - 1] continue         
if j > i + 1 and nums[j] =  nums[j - 1] continue        
if k > j + 1 and nums[k] =  nums[k - 1] continue          
if l > k + 1 and nums[l] =  nums[l - 1] continue         
**method 3**: improve method 2 using two pointers for the inner two loops O(n^3) time and O(1) space       
**method 4**: use two pointers for outer and inner two loops          
```        
i = 0 up to len - 3: 
    if nums[i] > target / 4: return result list  
    for j = len - 1 down to i + 3  
       if nums[j] < target / 4: break //too large 
       complementSum = target - nums[i] - nums[j]
       l = i + 1, r = j - 1
       while (l < r)  
           if sum of nums[l] and nums[r] > complementSum r--
           else if the sum < complementSum l++
           else: 
               add the four numbers [i,l,r,j] into the result list // l++, r--
               while(++l < r && nums[l] == nums[l - 1]) continue; //while (l < r &&) l++
               while(l < --r && nums[r] == nums[r + 1]) continue; //while (l < r &&) r--
      while (j >= 1 && nums[j] == nums[j - 1]) j--; //skip duplicate
   while (i < len - 1 && nums[i] == nums[i + 1]) i++; //skip duplicate
return result
```     
**method 5**: 2 nested for loops + HashMap<sum, pair of indices>              
get all the pairs O(n^2), skip duplicate every two numbers if (j > i + 2 && num[j] == num[j - 2]) continue;           
For each pair, check each pair of sum = target - pairSum and skip duplicated indices    
[ia, ib], [ic, id]: ia < ib and ic < id => check duplicate: ia = ic or ia = id or ib = ic or ib = id         
O(k*n^2) time and space, where k is the maximum size of the lists holding pairs with complemented pair sum.         
 the range of k: Basically the more distinct pair sums we get, the smaller k will be.         
if all the pair sums are different from each other, k will just be 1.          
if we have many repeated elements, in extreme case: k ∝ n^2, [we already get rid of many of them during iteration]                 
On average k will be some constant between 1 and n for normal elements distribution in the original 1D array.          
So on average, our algorithm will go in O(n^2) but with the worst case of O(n^3).            

### 454 4SumII        
_input_: four lists A, B, C, D of integer values         
_output_: how many tuples (i, j, k, l) that A[i] + B[j] + C[k] + D[l] is zero        
_assumption and constraints_:        
all A, B, C, D have **the same length** of N where 0 ≤ N ≤ 500.         
All integers are in the range of -2^28 to 2^28 - 1 and the result are guaranteed to be at most 2^31 - 1.        
**method 1**: brute force nested 4 loops O(n^4) time and O(n^4) space           
check the sum of all quadruplets and if the sum = target, result++                                       
**method 2**: pre sum two arrays of A + B and C + D O(n ^ 2) space         
store all n^2 possibilities of A[i] + B[j] in aPlusB and C[i] + D[j] in cPlusD                           
iterate all 2sums in two arrays and if aPlusB[i] == cPlusD[j] result++                           
**method 3**: two maps O(n^2) time and O(n^2) space        
store A[i] + B[j] and C[i] + D[j] with its count in abmap and cdmap                
iterate key in absum check if cdmap contains -key, result *= absum[key] * cdsum[-key]         
**method 4**: use one hash table O(n^2) time and O(n^2) space         
store all possibilities of A[i] + B[j] with its count in the abmap             
iterate all possibilities of C[i] + D[j] if its complement sum is already in map, result += map.get(complementSum)  
   
### 560. Subarray Sum Equals K       
_input_: an array of integers and an integer k                
_output_: the total number of continuous subarrays whose sum equals to k.         
_assumption_:          
The length of the array is in the range [1, 20,000].        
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

### 209. Minimum Size Subarray Sum              
_input_:  an array of n positive integers and a positive integer target
_output_: the minimal length of a contiguous subarray of which the sum ≥ s   
_corner case_: if there isn't one, return 0 instead     
**method 1**: brute force: O(n^2) time and O(1) space     
for each number num, get the smallest number of continuous numbers started from that number with sum >= target    
update the min length if it is larger than the current length     
to get the smallest length: continuously add the iterated number until the sum >= target     
sum is calculated from scratch each time: **repeated work** => we can use the result from the previous operation      
**method 2**: sliding window using two pointer O(n) time and O(1) space       
use two pointers to represent the start and end index of the subarray,     
if the current sum < target, move end right to increase the length   
once the sum >= target, repeatedly move start right to decrease the length until the sum < target, during which update the minLen if it is larger than the decreased length        
**method 3**: binary search the length O(nlogn) time and O(1) space       
if the subarray of midLen has sum >= target, endLen = midLen - 1, update minLen        
else beginLen = midLen + 1          

### 53. Maximum Subarray           
_input_: an integer array           
_output_: find the contiguous subarray within an array (containing at least one number) which has the largest sum.           
For example, given the array [-2,1,-3,4,-1,2,1,-5,4],          
the contiguous subarray [4,-1,2,1] has the largest sum = 6.        
**method 1**: brute force, select two boundary index, add numbers in the range O(n^3) time and O(1) space        
**improve**: use cumulative sum: O(n^2) time and O(1) space           
**method 2**: iterate in one pass using sum = 0, maxSum = nums[i]                            
i. if sum < 0 reset sum = nums[i], else sum += nums[i], update maxSum         
ii. sum = max(nums[i], sum + nums[i]), update maxSum       
**method 3**: divide and conquer: f(nums, left, right)         
leftMax = f(nums, left, mid - 1), rightMax = f(nums, mid + 1, max)
update the midMax = nums[mid] in left subarray from mid - 1 to left
update the midMax in right subarray from mid + 1 to right         
     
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





