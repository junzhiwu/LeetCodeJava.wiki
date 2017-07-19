### 4. Median of Two Sorted Arrays           
_input_: two sorted arrays nums1 and nums2 of size m and n respectively.             
_output_: the median of the two sorted arrays. The overall run time complexity should be O(log (m+n)).       
**essence**: if len = len1 + len2 is odd, return (len - 1) / 2th largest element            
if len is even, return average of (len / 2) th and (len / 2 + 1) th largest element         
general: return average of ((len1 + len2 + 1) / 2) th and ((len1 + len2 + 2) / 2) th largest element           
**method 1**: merge the two sorted arrays then get the median of the new sorted array                                          
**method 2**: find Kth Number in two sorted arrays using divide and conquer (recursion)                    
get midean of two arrays, if m1 < m2, the first half of array1 are not valid, skip them           
```java
i. findKthLargestElement(array1, start1, array2, start2, k)             
//basecase:             
if start1 > array1.len or start2 > array2.len return array[start + k - 1] of the other array         
if k = 1, return min(array1[start1], array2[start2])   
mid1 = array1[start1 + k / 2 - 1], mid2 = array2[start2 + k / 2 - 1] 
if mid1 < mid2 return findKthLargestElement(array1, start1 + k / 2, array2, start2, k - k / 2)
else return findKthLargestElement(array1, start1, array2, start2 + k / 2, k - k / 2)

ii. findKthLargestElement(array1, array2, k) //find the kth largest element
len1 > len2, return findKthLargestElement(array2, array1, k) //shorter array is first
if (len1 = 0) return array2[k - 1]
if (k = 1) return min(array1[0], array2[0])
mid1Idx = min(len1, k / 2), mid2Idx = min(len2, k / 2)
if (array1[mid1Idx - 1] > array2[mid2Idx - 1] 
    return findKthLargestElement(array1, Arrays.copyOfRange(array2, mid2Idx, len2), k - mid2Idx) 
else return findKthLargestElement(Arrays.copyOfRange(array1, mid1Idx, len1), array2, k - mid1Idx)
``` 
**method3**: [binary search](https://discuss.leetcode.com/topic/16797/very-concise-o-log-min-m-n-iterative-solution-with-detailed-explanation/2) in two arrays without another module      
```java
if (len1 < len2) return findMedianSortedArrays(array2, array1)  //make longer array first       
if (len2 = 0) return median of array1
left = 0, right = 2 * len2 
while (left <= right)
    int mid2 = (left + right) / 2;
    int mid1 = len1 + len2 - mid2;
    double L1 = mid1 == 0 ? Double.MIN_VALUE : nums1[(mid1 - 1) / 2];
    double L2 = mid2 == 0 ? Double.MIN_VALUE : nums2[(mid2 - 1) / 2];
    double R1 = mid1 == len1 * 2 ? Double.MAX_VALUE : nums1[mid1 / 2];
    double R2 = mid2 == len2 * 2 ? Double.MAX_VALUE : nums2[mid2 / 2];
    if (L1 > R2) left = mid2 + 1;
    else if (L2 > R1) right = mid2 - 1;
    else return (Math.max(L1, L2) + Math.min(R1, R2)) / 2;
return -1
```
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

### 483. Smallest Good Base         
_input_: given a string representing n,          
_output_: return the smallest good base of n in string format.           
_definition_: an integer n, we call k>=2 a good base of n, if all digits of n base k are 1.          
_assumption_: The range of n is [3, 10^18].          
The string representing n is always valid and will not have leading zeros.            
**subproblems*: smallest base k >= 2, if n can be formed by m 1s, we can get         
n = 1 + k + k^2 + k^3 + ... + k^(m-1)            
sum of [Geometric progression](https://en.wikipedia.org/wiki/Geometric_progression):n = (k^m - 1) / (k - 1)         
k decrease, m increase =>  smallest base k, m is as large as possible          
m's range: **n in [3, 10^18]**, k >= 2 => m >= 2 (3 = 11 if base k = 2)          
largest m => smallest k = 2 => mMax = log2(n + 1) => m in **[2, log2(n + 1)]**          
**trick**: k = n - 1, n = 11 => if not found k, return n - 1           
k's range: k >= 2, n = 1 + k + k^2 + k^3 + ... + k^(m-1) > k^(m-1) => k < n^(1 / (m - 1))       
=> **k in [2, power(n, (1 / (m - 1)) + 1)**       
**essence**: search m in decreasing order from mMax to 2, binary search k             
**trick**: use long to avoid overflow, Long.parseLong(String), String.valueOf(int/long)           
log2(num) = (Math.log(num + 1) / Math.log(2)           


 
 
