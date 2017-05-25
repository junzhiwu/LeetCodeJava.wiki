Bit manipulation uses the bitwise operations: AND (&), OR(|), XOR(^), NOT(~), and bit shifts(<< >>).
Bit manipulation reduces the need to loop over a data structure and speed up calculation due to parallel process.

**Basics**
Bit-wise operators & (and), | (or), ~ (not) and ^ (exclusive-or, xor) and shift operators a << b and a >> b.         
Set union A | B        
Set intersection A & B         
Set subtraction A & ~B        
Set negation ALL_BITS ^ A or ~A           
Set ith bit A |= (1 << i)         
Clear ith bit A &= ~(1 << i)          
Test ith bit (A & 1 << i) != 0         
Extract last bit A & -A or A & ~(A-1) or x ^ (x & (x-1))         
Remove last bit A & (A-1)         
Get all 1-bits ~0         

### Arithmetic Operations        
**Sum**        
### 371. Sum of Two Integers
_input_: two integers a and b,        
_output_:sum of a and b, you are not allowed to use the operator + and -.         
**method 1**: sum =  a ^ b, carry: a & b    
return b = 0?  a : sum((a ^ b), (a & b) << 1)      
**Multiplication**          
**Subtract**         
**Division**        
**Power**         
**Calculate power of n base on x**      
case: n >= 0 and n < 0      
x^(1010)2 = x^(101)2 * x^(101)2,     
x^(101)2 = x^(100)2 * x^(1)2 = x^(10)2 * x^(10)2 * x^(1)2 
```
result = 1.0
if (n < 0) 
    n = -n
    x = 1 / x
while (n != 0) 
    if ((n & 1) == 1) result *= x
    x *= x
    n >>>= 1 
```
**Is power of n**        
**method 1**: use definition (iteration and recursion) O(log n) time and O(1) space        
num > 0 && num == 1 || (num % n == 0 && isPowerOfN(num))      
**method 2**: use bitMask (2 or 4 or num that is power of 2)          
for n = 2: only one bit set, so we just check num & (num - 1) == 0         
for n = 4: only the bit at one of every two bits,not only power of 2, but follow pattern 01010101...     
int bitMask = 0x55555555     
so we check (num & (num - 1)) == 0 && (num & bitMask) != 0   
**method 3**: use n^m % num == 0        
the method is only applid for prime number num,       
**method 4**: logn(num) is an integer       
(log10(num)/log10(n)) % 1 == 0        

**^ tricks**        
Use ^ to remove number that appears even number times.               
Use ^ and & to add two integers        
| tricks: Keep as many 1-bits as possible         
Find the largest power of 2 (most significant bit in binary form) <= N
changing all right bits to 1: N |= (N >> 1), N |= (N >> 2) ... N |= (N >> 16), return (N + 1) >> 1;

& tricks
select certain bits: & with bitMask: reverseBit, majorityElement(| the majority bit),
**268. Missing Number**      
_input_: an array containing n distinct numbers taken from 0, 1, 2, ..., n      
_output_: the missing number        
**method 1**: O(n) time and O(1) space xor result of [0, n] with every number in array      
**method 2**: O(n) time and O(1) space: sum of [0, n] - every number in array        
**method 3**: if the array is sorted, use binary search O(log n) time and O(1) space               

### 136. Single Number      
_input_: an array of number with one appears once, the others appear two times     
_output_: the number appears once       
**method 1**: O(n) time and O(n) space use hashMap to count each value and find the one with 1 count      
code: for (Map.Entry<Integer, Integer> entry : map.entrySet()) ,entry.getValue(), entry.getKey()      
**method 2**: O(n) time and O(n) space: use HashSet to push and remove the repeat and remains the only one left              
**method 3**: O(n) time and O(1) Spcce: use Xor operation for all number to clear the repeated number        
**method 4**: O(n) time and O(1) Spcce: for each bit, accumulate setbut for all numbers        
```
int result = 0;
for i = 1 up to 32
    int sum = 0;
    for (int num: nums) {
        if (((num >> i) & 1) == 1) {
             sum++;
             sum %= k;
        if (sum != 0)   result |= sum << i;
return result;
```              

### 137. Single Number II     
_input_: an array of number with one appears once, the others appear 3 times     
_output_: the number appears once     
**method 1**: O(n) time and O(n) space use hashMap to count each value and find the one with 1 count      
code: for (Map.Entry<Integer, Integer> entry : map.entrySet()) ,entry.getValue(), entry.getKey()      
**method 2**: O(n) time and O(1) Spcce: for each bit, accumulate setbut for all numbers        
**method 3**: 
ones = 0, twos = 0
ones = ones ^ num[i] & ~twos //first time, store that number in ones and twos is 0              
twos = twos ^ num[i] & ~ones //second time, clear that number in ones         
third time clear that number in both ones and twos           
```
int ones = 0, twos = 0, threes = 0;
for(int i = 0; i < nums.length; i++)
    ones = (ones ^ nums[i]) & ~twos;
    twos = (twos ^ nums[i]) & ~ones;//threes = (threes ^ nums[i]) & ~ones & ~twos;
return ones;
```    
**method 4**: inspired by logical circuit design and boolean algebra; counter - unit of 3;
```
current   incoming  next
a b            c    a b
0 0            0    0 0
0 1            0    0 1
1 0            0    1 0
0 0            1    0 1
0 1            1    1 0
1 0            1    0 0
a = a&~b&~c + ~a&b&c;
b = ~a&b&~c + ~a&~b&c;
//return a|b since the single number can appear once or twice;

int t = 0, a = 0, b = 0;
for(int num: nums) {
    t = (a&~b&~num) | (~a&b&num);
    b = (~a&b&~num) | (~a&~b&num);
    a = t;
return a | b;
```

### 260. Single Number III      
_input_: an array of number with two elements appear only once and all the other elements appear exactly twice           
_output_: the two numbers that appear once 
**method 1**: O(n) time and O(n) space use hashMap to count each value and find the numbers with 1 count      
code: for (Map.Entry<Integer, Integer> entry : map.entrySet()) ,entry.getValue(), entry.getKey()      
**method 2**: O(n) time and O(1) space: extract the xor of the two single numbers, get the lowest different set bit and group numbers into two groups (that bit is set or not), do xor opeartion and get those two single numbers          

Maximum Product of Word Lengths

Given a string array words, find the maximum value of length(word[i]) * length(word[j]) where the two words do not share common letters. You may assume that each word will contain only lower case letters. If no such two words exist, return 0.

Example 1:
Given ["abcw", "baz", "foo", "bar", "xtfn", "abcdef"]
Return 16
The two words can be "abcw", "xtfn".
Example 2:
Given ["a", "ab", "abc", "d", "cd", "bcd", "abcd"]
Return 4
The two words can be "ab", "cd".
Example 3:
Given ["a", "aa", "aaa", "aaaa"]
Return 0
No such pair of words.
Solution

Since we are going to use the length of the word very frequently and we are to compare the letters of two words checking whether they have some letters in common:

using an array of int to pre-store the length of each word reducing the frequently measuring process;
since int has 4 bytes, a 32-bit type, and there are only 26 different letters, so we can just use one bit to indicate the existence of the letter in a word.
int maxProduct(vector<string>& words) {
    vector<int> mask(words.size());
    vector<int> lens(words.size());
    for(int i = 0; i < words.size(); ++i) lens[i] = words[i].length();
    int result = 0;
    for (int i=0; i<words.size(); ++i) {
        for (char c : words[i])
            mask[i] |= 1 << (c - 'a');
        for (int j=0; j<i; ++j)
            if (!(mask[i] & mask[j]))
                result = max(result, lens[i]*lens[j]);
    }
    return result;
}
Attention

result after shifting left(or right) too much is undefined
right shifting operations on negative values are undefined
right operand in shifting should be non-negative, otherwise the result is undefined
The & and | operators have lower precedence than comparison operators
Sets
All the subsets
A big advantage of bit manipulation is that it is trivial to iterate over all the subsets of an N-element set: every N-bit value represents some subset. Even better, if A is a subset of B then the number representing A is less than that representing B, which is convenient for some dynamic programming solutions.

It is also possible to iterate over all the subsets of a particular subset (represented by a bit pattern), provided that you don’t mind visiting them in reverse order (if this is problematic, put them in a list as they’re generated, then walk the list backwards). The trick is similar to that for finding the lowest bit in a number. If we subtract 1 from a subset, then the lowest set element is cleared, and every lower element is set. However, we only want to set those lower elements that are in the superset. So the iteration step is just i = (i - 1) & superset.

vector<vector<int>> subsets(vector<int>& nums) {
    vector<vector<int>> vv;
    int size = nums.size(); 
    if(size == 0) return vv;
    int num = 1 << size;
    vv.resize(num);
    for(int i = 0; i < num; ++i) {
        for(int j = 0; j < size; ++j)
            if((1<<j) & i) vv[i].push_back(nums[j]);   
    }
    return vv;
}
Actually there are two more methods to handle this using recursion and iteration respectively.

Bitset
A bitset stores bits (elements with only two possible values: 0 or 1, true or false, ...).
The class emulates an array of bool elements, but optimized for space allocation: generally, each element occupies only one bit (which, on most systems, is eight times less than the smallest elemental type: char).

// bitset::count
#include <iostream>       // std::cout
#include <string>         // std::string
#include <bitset>         // std::bitset

int main () {
  std::bitset<8> foo (std::string("10110011"));
  std::cout << foo << " has ";
  std::cout << foo.count() << " ones and ";
  std::cout << (foo.size()-foo.count()) << " zeros.\n";
  return 0;
}