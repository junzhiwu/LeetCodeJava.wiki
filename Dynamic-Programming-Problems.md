### LeetCode 70. Climbing Stairs         
_input_: a positive integer number num, it takes n steps to reach to the top.          
_output_: number of distinct ways can you climb to the top      
**method 1**: recursion r
``` 
if (n <= 1) return 1;
return climbStairs(n - 1) + climbStairs(n - 2);
```
**method 2**: DP with top down memoization     
```
use an array result[n+1]
result[0] = result[1] = 1;
for (i = 2 up to n) 
   result[n] = result[n - 1] + result[n - 2]
```   
**method 3**: DP with bottom up iteration  (improve the space complexity to O(1)    
```
int i0 = 1, i1 = 1
for (i = 2 up to n) 
  tmp = i1 + i0
  i0 = i1
  i1 = tmp
return i1   
``` 
### LeetCode 338. Counting Bits       
_input_: a non negative integer number num          
_output_: For every numbers i in the range 0 ≤ i ≤ num calculate the number of 1's in their binary representation      
**method 1**: brute force, for each number calculate the 1's count O(n*count1(integer))     
count 1's bit: 
```
while (n != 0) 
   count++;
   n &= (n - 1)
```  
**method 2**: a recurrence for this problem is  
result[i] = result[i - largestPowerOf2] + 1
```
//if i is the current largestPowerOf2, update largestPowerOf2
lastPower2 = 1
if (lastPowerOf2 << 1 == i) lastPower2 <<= 1;
result[i] = result[i - largestPowerOf2] + 1
```
**example**:  
```
1   2    3    4    5    6    7    8      9     10     11      number
1   10  10   100  100  100  100  1000  1000   1000   1000     largestPowerOf2
1   1<<1     2<<1                 4<<1                        
if i = 6 (110), current largest power of 2 = 100,    
result[110] = result[110 - 100] = result[10] + 1 = (result[10 - 10] + 1) + 1= (result[0] + 1) + 1 = 2, 
result[1001] = result[1001 - 1000] + 1 = result[1] + 1,
```
**method 3**: An easy recurrence for this problem is f[i] = f[i >> 1] + LSB.    
```
result[i] = result[i >> 1] + i & 1
result[110] = result[011] + 0 = (result[01] + 1) + 0 = ((result[0] + 1) + 1)+ 0 = 2, 
result[1001] = result[0100] + 1 = (result[010] + 0) + 1 = ((result[001] + 0) + 0) + 1    
             = (((result[000] + 1) + 0) + 0) + 1 = 2
```  

### LeetCode 523. Continuous Subarray Sum     
_input_: an integer array, and a target value k 
_output_: check if the array has a continuous subarray of size at least 2 that sums up to the multiple of k, that is, sums up to n*k where n is also an integer.  
_constraints_: k could be 0   
**method 1: brute force: check all subarray to check whether the sum is multiple of k   
if k = 0 and subarray sum is 0, return true    
if k != 0 and subarray sum % k == 0 return true   
TLE    


