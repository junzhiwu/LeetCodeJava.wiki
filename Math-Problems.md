- [Arithmetic using different data structure](#m1)
- [find the rule](#m2)

<a name="m1" />

# Arithmetic using different data structure
> corner cases        
multiplication: if one factor is 0, return 0       
division: avoid the case where the divisor is 0          
power: exponent = 0 or base is 1: return 1         
sum: initialize carrier = 0, update sum = sum % 10, carrier = sum /10              

### compare two number strings          
**method**: we cannot use str1.compareTo(str2)             
counterexample: 1111111 vs 5
The value 0 if the argument is a string lexicographically equal to this string;         
a value less than 0 if the argument is a string lexicographically greater than this string;       
a value greater than 0 if the argument is a string lexicographically less than this string.       
```
compare (string a, string b)
if(a.length() != b.length()) return a.length() - b.length();
return a.compareTo(b)
~~~~~~~~~~~~~~~~~~~~~~~~~
int i = 0;
while(i < a.length() && a.charAt(i) == b.charAt(i)) i++;
return i == a.length() ? 0: a.charAt(i) - b.charAt(i);
~~~~~~~~~~~~~~~~~~~~~~~~~
```
**【linked list】**: dummy node, check corner case of null          
### 369. Plus One Linked List        
_input_:  a non-negative integer represented as non-empty a singly linked list of digits.           
_output_: plus one to the integer and return it as a linked list.           
**assumption**: The digits are stored such that the most significant digit is at the head of the list.        
**essence**: from right to left: if digit < 9, digit++ and break, if digit = 9, set it 0 then plus1(next left)                                       
**method 1**. plus 1 and convert it into the linked list: 如果超过最大值 Integer.MAX_VALUE，overflow          
**method 2**. use stack to reverse digit, then each time plus 1 O(n) time and O(n) space                 
```
while (stack is not empty) 
   newNode ListNode(if popped digit < 9 digit + 1, else 0)
   append the newTail and udpate newTail = newNode
   if digit < 9 break
if stack is empty and newTail.val = 0 (all digits are 9), insert 1 before newTail and return     
else add all digits reversely then return 
```   
**method 3**. recursion O(n) time and O(n) space          
recursively get the carry, if carry(head) = 0, return head, else insert node of value 1 then return (all 9 digits)          
carry(node)recursion:         
basecase: if node is null return 1 (initially)        
recursive call 1: carry = carry(node.next), if carry = 0, return 0            
recursive call 2: (carry = 1), plus 1 then update carry and return carry         
**method 4**: recursion without using carry O(n) time and space        
base case if head is null return new ListNode(1)       
newNode plus1 = f(head.next)
recursive call 1: if head.next != plus1 head.val++, if head.val <= 9 (after plus 1) return head         
recursive call 2: head.val = 0 (origial digit = 9), plus1.next = head return plus1         
**trick**: initially plus1 = node(1), if digit is 9, return node(1)-> node(0), else return same node(digit + 1)         
**trick**: use reference equality, change the value not affect            
**method 5**. two pointers O(n) time and O(1) space        
use dummy node, set value dummy node 0 initially, firstNon9 = dummy, cur = dummy          
use 2 pointers to find the first non-9 digit node, if its next is not null, set all the next node's value 0         
increment firstNon9 node's value, if all digits are 9, firstNon9 node = dummy node, which is now 1         
return dummy.val = 0? dummy.next: dummy          

### 2 Add Two Numbers        
_input_: two **non-empty** linked lists representing two non-negative integers.           
_output_: Add the two numbers and return it as a linked list.           
**assumption and constraint**:           
The digits are stored in reverse order and each of their nodes contain a single digit.            
assume the two numbers do not contain any leading zero, except the number 0 itself.           
_corner case_:           
i. both null and carrier = 0 return null, 2) one is null, return the other           
ii. at least one is not null: sum and mod, update the carrier                        
**method 1**. calculate the sum and convert it into the linked list: 如果超过最大值 Integer.MAX_VALUE，overflow          
**method 2**. as long as one list is not null or carrier != 0, get the sum, new node and update the carrier           
use iteration (can change one input, if that list is longer reduce space)          
use tail recursion method, base case: both lists are null, else update the node and repeat operation in next node           
        
### 445 add two numbers II        
_input_: two **non-empty** linked lists representing two non-negative integers.           
_output_: Add the two numbers and return it as a linked list.           
**assumption and constraint**:           
The most significant digit comes first and each of their nodes contains a single digit.            
assume the two numbers do not contain any leading zero, except the number 0 itself.               
_corner case_:           
1) both null and carrier = 0 return null, 2) one is null, return the other           
2) at least one is not null: sum and mod, update the carrier                        
**method 1**. reverse the two lists, add them (like add two numbers) reverse the result O(n) time and O(n) space                    
**Follow up**: What if you cannot modify the input lists? In other words, reversing the lists is not allowed.                        
**idea**：we cannot modify the input, but we can reversely add the digits: add from right to right          
**method 2**: use two hashMaps to store <index, value> of two lists         
record <index, value> and increment index       
add from right right to left (decrement index) then update the new tail pointer         
**method 3**: use two stacks to store the value of each node (without index), then reversely add the nodes.           
**method 4**: use recursive method, first both go to the last node, then do the sum, consider the different length
```
helper (longList l1, shortList l2, lenDiff)
  【base case】if l1 = null return null 
  【recursive call】
   newNode = lenDiff = 0 ? l1.val + l2.val: l1.val 
   nextNode = lenDiff = 0 ? helper(l1.next, l2.next, 0): helper(l1.next, l2, lenDiff - 1)
  【handle the carry】if nextNode.val > 9 newNode.val++; nextNode.val = nextNode.val % 10 
  【combine the nodes】newNode.next = nextNode; 
  【terminate】return newNode;
```
**method 5**: use two pointers (plus one)            
get difference (diff) of length of two lists and make l1 the longer list, l2 the shorter list (swap)         
append the first diff nodes of l1 to a dummy node (initial value 0)         
make **tail** point to the last suplus node and **lastNot9Node** point to the last not 9 digit in the diff nodes       
l1 + l2: get the sum of two nodes from left to right         
```
while (l1cur != null)
   sum  = l1.val + l2.val
   if (sum >= 10)
      sum -= 10;  lastnot9node.val++; 
      set the value of nodes after lastnot9node (all 9 digits) to 0
      lastnot9node = tail; 
   end if    
   tail.next = new ListNode(sum); //append new node
   update lastnot9node to the new node if sum != 9 // lastnot9node = tail.next;
   tail = tail.next;
   l1 = l1.next;
   l2 = l2.next;
```
return dummy.val = 0 ? dummy.next : dummy (now dummy.val = 1)           
       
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

### 415. Add Strings                       
_input_: two non-negative integers num1 and num2 represented as string                                   
_output_: return the sum of num1 and num2 as String                
**constraints and assumptions**:        
The length of both num1 and num2 is < 5100.             
Both num1 and num2 contains only digits 0-9.             
Both num1 and num2 does not contain any leading zero.             
You must not use any built-in BigInteger library or convert the inputs to integer directly.                             
**method**: add each digit from right to left                   
update sum and carry of sum of a1 = aDigit or 0,  b1 = bDigit or 0,  c (carry)                                
sum: (a1 + b1 + c) % 10 + "" or (char) (sum % 10 + '0');
]carry c: (a1 + b1 + c) / 10  or sum >= 10 ? 1: 0                                   
i. while one of a, b, c is 1, iterate two strings and append result to StringBuilder then reverse the result                 
ii. change the char Array of longer string and return (carry == 1 ? "1" : "") + new String(array)                                    
[67](https://github.com/junzhiwu/LeetCodeJava/wiki/Bit-Manipulation-Problem#b2)       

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
### 412 FizzBuzz
_essence_： 被3 整除”Fizz”,被5整除“Buzz”, 被15整除”FizzBuzz"
if i % 3 = 0 and i % 5 = 0 list.add(fizzBuzz)
else if i % 3=0 list.add(fizz)
else if i % 5 =0 list.add(buzz)
else list.add(Integer.toString(i))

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
 
### 65. Valid Number          

<a name="m2" />

# Find the rule          
### 258. Add Digits         
_input_: a **non-negative** integer num       
_output_: repeatedly add all its digits until the result has only one digit, return the result            
*hint*:        
A naive implementation of the above process is trivial. Could you come up with other methods?             
What are all the possible results?             
How do they occur, periodically or randomly?             
You may find this Wikipedia article useful.          
*essence**: 找树根，将大于10的数的各个位上的数字相加，若结果还大于0的话，则继续相加，直到数字小于10为止          
**method 1**: use the definition of finding the root of number                  
while (num / 10 > 10) 
    int sum = 0
    while (num > 0) 
        sum += num % 10
        num /= 10 
    num = sum
return num
**method 2**: find the rule     
```    
0            1     2     3     4     5     6     7     8     9      
            10     11    12    13    14    15    16    17   18
    %9 =     1     2     3     4     5     6     7     8     0 (num != 0)      
```
the rule: the result repeat every 9, when num > 9, result = num % 9         
corner case: num % 9 = 0, if num = 0, return 0, else return 9        
return (num - 1) % 9 + 1           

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

### 400 Nth Digit        
_input_: an integer         
_output_: Find the nth digit of the infinite integer sequence 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, ...                       
_note_: n is positive and will fit within the range of a 32-bit signed integer (n < 231).                      
**idea**: The result will only be within 0 - 9, can we find a cycle?           
For input 1 to 20, the result is:           
1, 2, 3, 4, 5, 6, 7, 8, 9, 1, 0, 1, 1, 1, 2, 1, 3, 1, 4, 1, 5           
No cycle found. While we can find that digits matter! The result sequence should be like:           
1 - 9: 1*9=9 in total           
10 - 99: 2*90=180 in total           
100 - 999: 3*900=2700 in total           
Then, 4*9*1000, 5*9*10000, 9K *10^(k-1)           
For input 12345, we have 9+180+2700<12345<9+180+2700+36000, so the corresponding number is 1000+.            
12345 - 9(len = 1) - 180(len = 2) - 2700(len = 3)  = 9456 < 36000(len = 4)             
the range where 12345th number a digit in start + 9455 / 4 = 1000(start) + 2363(index)= 3363.                   
the digit's position is: 9455 % 4 = 3, so the result should be 3th char in 3363, which is 3             
For 12346: 3, for 12347: 3, for 12348: 6, for 12349: 4           
**method**: len: number of digits, count: size of numbers in each range, start: 1, 10, 100....          
each time we decrease input from len * count and update len++, count *= 10, start *= 10           
when input < len*count, input is a digit in the number start + (input - 1)/len, we convert it to string                     
the position in the range is (input - 1)% len, so we return the (input - 1) % len th letter             

### 60. Permutation Sequence          
_input_: Given n and k,        
_output_: By listing and labeling all of the permutations in order, return the kth permutation sequence.            
_note_: The set [1,2,3,…,n] contains a total of n! unique permutations.           
Given n will be between 1 and 9 inclusive             
**method 1**: get [nextPermutation](https://github.com/junzhiwu/LeetCodeJava/wiki/Rearrange,-Reverse,-Rotate-Problems#h1) k times for "123...n"          
**method 2**: find the rule         
```java        
n = 4, k = 17 (3!= 6, 4!= 24) 
1234
1243
1324
1342
1423
1432
--------------
2134
2143
2314 
2341
2413
2431
--------------
3124
3142
3214
3241
3412	<--- k = 17
3421
--------------
4123
4132
4213
4231
4312
4321  
--------------
1,2,3,4 on the first digit appears 6 (3!) times,           
given fix first digit, each of the other 3 remaining numbers appear 2 (2!) ( on the second digit,        
given fix first and second digit, the other 2 remainign numbers appear once,           
given fix 1st, 2nd and 3rd digit, the 4th digit appears only once.          
17th sequence is 16th (0 based)       
the 1st digit: one of 1,2,3,4，each appears 3！= 6 times, 16 / 6 = 2，i.e. 1, 2, [3], 4           
the 2nd digit，k -> 16 % (3!) = 4，each of the remaing numbers appears 2！= 2 times，4 / 2 = 2，i.e. 1, 2, [4]
the 3rd digit，k -> 4 % (2!) = 0，each of the remaing numbers appear 1！= 1 time, 0 / 1 = 0，i.e. [1], 2
the 4th digit，k -> 0 % (1!) = 0，each of the remaing numbers appear 0！= 1 time, 0 / 1 = 0，i.e. [2] 
```
so the **rule** is:             
a1 = k / (n - 1)!             
k1 = k % (n - 1)!             
a2 = k1 / (n - 2)!             
k2 = k1 % (n - 2)!             
...             
an-1 = kn-2 / 1!             
kn-1 = kn-2 / 1!             
an = kn-1 / 0!             
kn = kn-1 % 0!             
**trick**: store factorial of 0 - n into factorial[n]           
```java
for (int i = 1; i < n; i++) factorial[i] = factorial[i - 1] * i;            
for (int i = n; i >= 1; i--) {
    int j = k / factorial[i - 1];
    k %= factorial[i - 1];
    result.append(num.charAt(j));
    num.deleteCharAt(j);
}                       
```