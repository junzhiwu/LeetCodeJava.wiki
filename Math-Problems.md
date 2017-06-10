> corner cases        
multiplication: if one factor is 0, return 0       
division: avoid the case where the divisor is 0          
power: exponent = 0 or base is 1: return 1          

### 412 FizzBuzz
_essence_： 被3 整除”Fizz”,被5整除“Buzz”, 被15整除”FizzBuzz"
if i % 3 = 0 and i % 5 = 0 list.add(fizzBuzz)
else if i % 3=0 list.add(fizz)
else if i % 5 =0 list.add(buzz)
else list.add(Integer.toString(i))

### LeetCode 2 Add Two Numbers           

### LeetCode 66 Plus One        
_input_: a non-empty array of digits         
_outpu_: plus one to the integer.         
_assumption and constraints_:        
The integer do not contain any leading zero, except the number 0 itself.         
The digits are stored such that the most significant digit is at the head of the list.               
_essence_: from the LSB to MSB, if digit < 9, plus 1 and return, if digit = 9, change it to 0 (repeat until MSB)         
if not return, return new array of length + 1, with the MSB of 1
**method 1**: in java, element has default value of 0, just set the first number in the new array as 1 and return            
_follow up_: if the input is an ArrayList, we just plus the last digit by 1         
iterate the list from right to left(2nd), if the current digit is 10, set it as 0, and add 1 to the previous digit           
check the first digit, if it is 10 set it as 0 and add 1 to 0th position       
return list      

### LeetCode 43. Multiply Strings          
_input_: two non-negative integers num1 and num2 represented as strings         
_outpu_: the product of num1 and num2.            
_assumption and constraints_:        
The length of both num1 and num2 is < 110.         
Both num1 and num2 contains only digits 0-9.          
Both num1 and num2 does not contain any leading zero.        
You must not use any built-in BigInteger library or convert the inputs to integer directly.                      
_corner case_: if nums1.equals("0") or nums2.equals("0") return "0"         
**method 1**: m digit * n digit = <= m + n digit     
```
for i = m - 1 down to 0, j = n - 1 down to 0 
  digit = ith digit in num1 * jth digit in num2 + result[i + j + 1]    
  result[i + j + 1] = digit % 10
  result[i + j] = digit / 10
```
### 172. Factorial Trailing Zeroes          
_input_: an integer n           
_output_: the number of trailing zeroes in n!.        
_constranitns_: Your solution should be in logarithmic time complexity.         
_method_:
10 is the product of 2 and 5, all trailing 0 is from factors 5 * 2. We need to know how many 2 and 5, and the number of zeros is the minimum of the number of 2 and the number of 5. Since multiple of 2 is more than multiple of 5, the number of zeros is dominant by the number of 5.        
Multiple of 5 provides one 5, multiple of 25 provides two 5 and so on.          
Note the duplication: multiple of 25 is also multiple of 5, so a multiple of 25 only provides one extra 5.         
**method 1**: so the basic solution: n/5 + n/5^2 + n/5^3 + n/5^4 + n/5^5 +...         
**method 2**: return n == 0? 0 : n / 5 + f(n / 5)      
         
### 204. Count Primes
_input_: a non-negative number               
_output_: the number of prime numbers less than n.        
_essence_: check prime    
**method 1**: check 1 - n-1 whether the number is prime: O(nlogn) time and O(1) space                
for (i = 2 to sqrt(n)) if n % i == 0 return false, return true;         
improve by removing the even number(false) except 2 (true)         
**method 2**: for each prime, we eliminate all its multiples  O(n) time and O(n) space             
use a boolean array notPrime, from 2 to n, if notPrime[i] is false, ++count and set all multiples of i to true           
**method 3**: for each odd prime i, we decrease n / 2 by the count of all multiples i * i + even * i < n         
improve method 2: O(n) time and O(1) space, O((n - 3) / 2)           
i. all even numbers except 2 are not prime, we initiate count as n / 2,        
ii. Starting with an odd prime-candidate above 2 (3), increment by to skip evens (which we know are not prime)
iii. i * i is composite, i * i + i is still composite since it has common factor of i,          
iv. i is a odd, i * i + odd * i = even, which is already removed, so we just consider i * i + even * i          
 

### 319. Bulb Switcher         
There are n bulbs that are initially off. You first turn on all the bulbs. Then, you turn off every second bulb. On the third round, you toggle every third bulb (turning on if it's off or turning off if it's on). For the ith round, you toggle every i bulb. For the nth round, you only toggle the last bulb. Find how many bulbs are on after n rounds.         
_input_: integer n       
_output_: from 1 to n find the count of perfect square number => (int) sqrt(n)          
**method 1**: from 1 to n count how many numbers have odd factors           
check if nth light is on => factor number of n is even (不包括1) => total factor number is odd          
**method 2**: from 1 to n count how many numbers have integer squareroot (the number is a square root)            
total factor number is odd => n's square root is an integer => (int) sqrt(n)^2 = n  (tail recursion/iteration)                    
**method 3**: 1 4 9 16 => 1, 2, 3, 4, so there are (int) sqrt(n) perfect square numbers: return (int) sqrt(n)                         
n's square root is an integer => n is a perfect square number => count the perfect square numbers
from 1 to n, all square numbers < n will be 1 4 ... n and the corresponding square roots will be 1 2... sqrt(n)           
```         
    1  2  3  4   5  
1   ✔️ ✔️ ✔️  ✔️  ✔️
2   ✔️ ❌ ✔️  ❌  ✔️ 
3   ✔️ ❌ ❌  ❌  ✔️
4   ✔️ ❌ ❌  ✔️  ✔️
5   ✔️ ❌ ❌  ✔️  ❌
```
if ith light is still on after ith round, i has even factors that is >= 2 => i has odd factors (including 1)      
=> i's square root is an integer (e.g. 4 = 2* 2) => i is a perfect square root         


