### symbol of DP problem            
i. optimal substructure: **recursive formula**                  
the optimal solution of size n is defined by the optimal solution of size n - 1                           
ii. overlapping subProblem: a subProblem of the same parameter is solved many times (use memoization)           
### solve a dynamic programming problem is a 4 step process:          
0. physical meaning of min/max[i] + induction rule          
1 check if DP is applicable: if the problem is defined in terams of smaller subproblems and suproblem overlap        
2 define recursion: find subProblems of the similar kind -> recursion            
   i. define the larger problem in terms of smaller problems of the same type;                      
   ii. solve the base case (leave rest to recursion)                     
   iii. add a terminating condition       
3 try memoization if a subproblem is solved multiple times, try to cache the solution (exponential2 polynomial)                
4 try solving the bottom-up, try to eliminate recursion and redefine solution in forwarding direction starting from the most basic case. In the process, we store only those results that will be required later (optimize space)                  
5 try optimize using greedy        
    
### top-down vs bottom up       
top-down: we have an understanding of the destination initially and we develop the means required to reach there            
look it from the top, we only solve the problems that are needed to get the solution of the main problem         
bottom-up: we have all means available and we move toward the destination           
all the subproblems are solved before getting to the main problem (we may solve more subprobles than we need)                     
**when top-down is better**: compute only the required             

**steps to get the induction rule**
draw the solution graph (strategy graph)
memorized search (优化时间复杂度, top down)
dynamic programming (bottom up)
greedy

**important two steps**
physical meaning of dp array(optimal subproblem)          
induction rule, where does the induction rule come from          
initial status (初始化状态)           
solution graph (top down)=> memorized search => dynamic programming(bottom up) => greedy            

### 55. [Jump Game](https://leetcode.com/articles/jump-game/)          
input: an array of non-negative integers representing your maximum jump length at that position.        
output: Determine if you are able to reach the last index.         
assumption: you are initially positioned at the first index of the array.           
**method 1**: backtracking         
**method 2**: top down memoization        
**method 3**: bottom down    
**method 4**: greedy method        
i. start from the first position, iterate each position,            
1 if we already pass the furthest position (i > furthestSofar) return false        
2 if the furthest position is larger than the last position, we must can reach the end, return true        
update the furthest position if furthestSofar < nums[i] + i  and repeat the process until we met situation 1 or 2                  
ii. start from the last position, iterate back and update the earliest position        
1 if the nums[i] + i >= lastPos, update lastPos          
if we can go back to the first position, we can travel to the end        
 
         
### LeetCode 70. Climbing Stairs         
_input_: a positive integer number num, it takes n steps to reach to the top.          
_output_: number of distinct ways can you climb to the top      
**method 1**: recursion relation
``` 
if (n <= 1) return 1;
return climbStairs(n - 1) + climbStairs(n - 2);
```
**method 2**: recursion with top down memoization     
```
use an array result[n+1]
result[0] = result[1] = 1;
for (i = 2 up to n) 
   result[n] = result[n - 1] + result[n - 2]
```   
**method 3**: recursion with bottom up iteration (DP)  (improve the space complexity to O(1)    
```
int Num0 = 1, Num1 = 1
for (i = 2 up to n) 
  tmp = Num0 + Num1
  Num0 = Num1
  Num1 = tmp
return Num1   
```     
        
### 377. Combination Sum IV (DP)        
_input_: an integer array with **all positive numbers and no duplicates**,         
_output_: find the number of possible combinations that add up to a positive integer target.           
allow duplicate sequence of different order       
e.g. [1, 2] 4 => 1 1 1 1, 1 1 2, 1 2 1, 2 1 1, 2 2         
**method 1**: recurion with backtracking (TLE)            
backtrack(nums, target, result[0], List<Integer> tmpResult): iterate num: nums and num <= target        
**method 2**: recursion relation        
```java
if target == 0  return 1;
return = ∑result(target - num) for num in nums and num <= target  //result(target)                     
```
**method 3**: recursion with top down memoization (hashMap)                   
**method 4**: recursion with bottom up 
```
use an array result[n+1]
result[0] = 1;
for (i = 1 up to n) 
    for (int num : nums)
        if (num <= i) result[i] += result[i - num]  
return result[n]
```   
**follow up**: if target >> nums.size        
sort nums, iterate i = 1 to target 
if i < num, break to avoid larger nonvalid num           
**follow up**:         
What if negative numbers are allowed in the given array?
How does it change the problem?          
What limitation we need to add to the question to allow negative numbers?            
The problem with negative numbers is that now the combinations could be **potentially of infinite length**.       
e.g. [-1, 1] 1 => [unlimited time (-1, 1), 1]           
So we should limit the length of the combination sequence, so as to give a bound to the problem.          


### LeetCode 338.[ Counting Bits](http://mp.weixin.qq.com/s?__biz=MzAwMDk1MTUyNw==&mid=2247484822&idx=1&sn=ec293aec713cc7ca0f956faad83a86be&chksm=9ae0501ead97d90801cdf3f1e5ca0d81b8c7ce8d9331677b2f4d2c50a715954b60603d467c9a&scene=42#wechat_redirect)       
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
**method 3**: An easy recurrence for this problem is f[i] = f[i >> 1] + LSB(least significant bit).      
O(n*size(num))time and O(n) space     
```
result[i] = result[i >> 1] + i & 1
result[110] = result[011] + 0 = (result[01] + 1) + 0 = ((result[0] + 1) + 1)+ 0 = 2, 
result[1001] = result[0100] + 1 = (result[010] + 0) + 1 = ((result[001] + 0) + 0) + 1    
             = (((result[000] + 1) + 0) + 0) + 1 = 2
```  
### 32. Longest Valid Parentheses     
_input_: a string s       
_output_:  the length of the longest valid (well-formed) parentheses substring.      
_essence_: the string containing just the characters '(' and ')'      
**method 0**: brute force O(n^3) time and O(n) space     
for each substring (O(n^2) time) check if it's valid O(n) using stack        
**method 1**: brute force O(n^2) time and O(1) space    
for each char as a left end, we check the longest valid parenthese substring and update     
record the left and right parenthesis number, if left < right, not valid   
**method 2**: use stacks O(n) time and O(n) space       
use a stack to store index of both ')" and '(', first position of ')' is -1 (used for get the length)          
```
when we find a “pair”, peek symbol is ( and current symbol is )
   pop the (, update maxLen with i - peekIndex       
otherwise push into stack  
```     
**improve**: 
use a “lastParentheseBegin” to store the latest unmatched ')' position, initially -1       
a stack [or array] to store ‘(‘ index only       
```
if met (, push the index 
if met ),
    if stack is empty, lastParentheseBegin = i
    else 
        pop the last ( if it exist
        if current stack is not empty, update maxLen with current length (i - peekIndex)
        else update maxLen with i - lastParentheseBegin
```
**improve**: stack to store the count of valid parenthesis )'s count      
```
count = 0, result = 0
for i = 0 to s.length() - 1
   if (s.charAt(i) == '(') { //met (
         stk.push(count);
         count = 0;
   } else if (!stack.isEmpty()) {//met ) and stack is not empty
         count += 1 + stack.pop();
         result = Math.max(result, count);
   } else {
         count = 0;
   }
return result * 2
```
**method 3**: use dynamic programming, O(n) time and O(n) space
```
int[] maxLen store the current max length of consecutive valid parentheses end at each index i      
all index of ( points indicate 0
start from the second symbol (index = 1)
if current is ) and last is (,
    if the current pair contains the first two symbol (i < 2), maxLen[i] = 2, ( position is always 0
    else  // before the pair there is another symbol (i >= 2),
        maxLen[i] = max[i - 2]  + 2
    update curMaxLen if maxLen[i] is larger
elif current is ) and last is ), 
   //check the position before the current longest valid parentheses, whose end position is i - 1
   startIndex = i - 1 - maxLen[i - 1]
   if startIndex exist (>= 0) and s.charAt(startIndex) = (
        if startIndex - 1 exist and s.charAt(startIndex -1) = (
            maxLen[i] = maxLen[i - 1] + 2 + maxLen[startIndex - 1]
        else maxLen[i] = maxLen[i - 1] + 2
   update curMaxLen if maxLen[i] is larger
```
**method 4**: scan two times O(n) time and O(1) spaces   
from left to right then from right to left          
each time when we met a (, left ++, when we met ), right++        
[L] if left < right, reset left = right = 0, else if left = right, we have match substring, update maxLen       
[R] if right < left, reset left = right = 0, else if left = right, we have match substring, update maxLen
there is a situation that the left valid parentheses' count is less than right 

### LeetCode 516. Longest Palindromic Subsequence       
_input_: a string s       
_output_: the longest palindromic subsequence's length in s          
**method 1**: brute force, two pointers O(2^n)        
```
f(s, l, r) 
  if l = r return 1
  if l > r return 0
  return s[l] = s[r]? 2 + f(s, l + 1, r - 1): Math.max(f(s, l + 1, r), f(s, l, r - 1))
```    
**method 2**: top down with memoization O(n^2)     
```
int[][] maxPalinLen[len][len] //maxPalinLen[l][r] store the max length of palindrome substring in s[l, r]
f(maxPalinLen, s, l, r) 
  if l = r return 1
  if l > r return 0
  if maxPalinLen[l][r] > 0 return maxPalinLen[l][r]
  return s[l] = s[r]? 2 + f(maxPalinLen, s, l + 1, r - 1): 
                 Math.max(f(maxPalinLen, s, l + 1, r), f(maxPalinLen, s, l, r - 1))
```      
**method 3**: bottom up 
```
maxPalinLen[i][j] stores the longest palindromic subsequence's length of substring(i, j)
Initialization: maxPalinLen[i][i] = 1
State transition:
maxPalinLen[i][j] = maxPalinLen[i+1][j-1] + 2                           if s.charAt(i) == s.charAt(j)    
                    Math.max(maxPalinLen[i+1][j], maxPalinLen[i][j-1])  otherwise
int[][] maxPalinLen[len][len] 
for (int i = len - 1; i >= 0; i--) {
    maxPalinLen[i][i] = 1;
    for (int j = i + 1; j < len; j++) {
        maxPalinLen[i][j] = s.charAt(i) == s.charAt(j)? maxPalinLen[i+1][j-1] + 2 :
               Math.max(maxPalinLen[i+1][j], maxPalinLen[i][j-1]);
    }
}
return maxPalinLen[0][len-1];  
```
### 53. Maximum Subarray        
### 121/122/123. Best Time to Buy and Sell StockI/II/III           
### 523. Continuous Subarray Sum         
_input_: an integer array, and a target value k 
_output_: check if the array has a continuous subarray of size at least 2 that sums up to the multiple of k, that is, sums up to n*k where n is also an integer.  
_constraints_: k could be 0   
**method 1**: brute force: check all subarrays to check whether the sum is multiple of k   
if k = 0 and subarray sum is 0, return true    
if k != 0 and subarray sum % k == 0 return true   
**method 2**: check all subarrays, DP with sum cached      
sum[i][i] = nums[i]     
sum[i][j] = sum[i][j - 1] + sum[j][j]     
if (sum[i][j] % k == 0 or both sum[i][j] and k are 0) return true     
**method 3**:      
subsum[n + 1]   
subsum[i] = sum of number from index 0 to index i      
```
for i = 0 up to n - 1
    for j = i + 2 up to n    
         if (k = 0 and subsum[i] = subsum[j] || k != 0 and (subsum[j]-subsum[i]) & k== 0)   
             return true;
return false
```
**method 4**: each time record the subsum % k value with current index (use hashMap)       
if the mod value already exist and the corresponding index is more than 1 item apart     
```
Map<Integer, Integer> modk = new HashMap<>();
modk.put(0, -1);
for int i = 0 up to n - 1
   sum += nums[i];
   if (k != 0) sum %= k;
   pre = modk.get(sum);
   if (pre != null) 
       if (i - pre > 1) return true;
   else modk.put(sum, i);
return false
```      
### 241. Different Ways to Add Parentheses       
_input_: string s      
_output_: all possible results from computing all the different possible ways to group numbers and operators.   
_assumption_: The valid operators are +, - and *.       
**method 1**: recursion + divide and conquer     
for each operator, we divide the input into two parts and recursively call the function 
base case: if the current result list is empty (no opeartor), we add the Integer value of the substring (operand)     
**method 2**: memoization     

### 629. K Inverse Pairs Array                 

## substring/subarray optimal problem
### 5. Longest Palindromic Substring
