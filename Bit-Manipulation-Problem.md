Bit manipulation uses the bitwise operations: AND (&), OR(|), XOR(^), NOT(~), and bit shifts(<< >>).              
Bit manipulation reduces the need to loop over a data structure and speed up calculation due to parallel process.           
- [Bit manipulation basics](#b1)          
- [Arithmetic Operations](#b2)            
- [Find specific number](#b3)
- [count bits](#b4)
- [reverse and swap mask](#b5)         
- [bit mask](#b6)         

421, 411, 401, 393, 320, 

<a name="b1" />    
     
## Bit manipulation basics          
Bit-wise operators & (and), | (or), ~ (not) and ^ (exclusive-or, xor) and shift operators a << b and a >> b.         
Set union A | B        
Set intersection A & B         
Set subtraction A & ~B        
Set negation ALL_BITS ^ A or ~A           
Set ith bit A |= (1 << i)         
Clear ith bit A &= ~(1 << i)          
Test ith bit (A & 1 << i) != 0         
Extract LSB bit A & -A or A & ~(A-1) or x ^ (x & (x-1)): 260 method2       
Remove LSB bit A & (A-1)         
Get all 1-bits ~0         
only keep msb set: N = 31 if ((m & (1<<N)) == 0) N--
**^ tricks**        
Use ^ to remove number that appears even number times.               
Use ^ and & to add two integers        
| tricks: Keep as many 1-bits as possible         
Find the largest power of 2 (most significant bit in binary form) <= N
changing all right bits to 1: N |= (N >> 1), N |= (N >> 2) ... N |= (N >> 16), return (N + 1) >> 1;

**& tricks**
select certain bits: & with bitMask: reverseBit, majorityElement(| the majority bit)       

**note:**       
the result of shifting left(or right) too much is undefined
right shift operation is only used for nonnegative steps,      
the result of right shifting on negative values is undefined
The & and | operators have lower precedence than comparison operators

**tricks** 
>**swap bit**         
used for: reverse bit (divide and conquer (16, 8, 4, 2, 1) or symmetrically swap bits at two ends         
find the closest integer with the same bit set number: swap two rightmost consecutive bits that differ            
**bit map**      
integer: 32 bits,     
the bitMap of an integer array is bitMap |= (1 << i if ith bit of num is set)        
major element: find the bit in 32 bits with count > n/2     
calculate bitMap for each number in an array     
for each character c in a word[i] (string), bitMapOfWord[i] |= 1 << (c - 'a');       
check that two words have no common letter: (word[i] & word[j]) == 0         
the ith bit of a number is set: (num & (1 << i)) != 0      
total Hamming distance: count that m numbers with ith bit set, result += m * (arrayLen - m) (different pair #)     

<a name="b2" />    
     
## Arithmetic Operations         
### 371. Sum of Two Integers       
_input_: two integers a and b,        
_output_:sum of a and b, you are not allowed to use the operator + and -.         
**method 1**: sum =  a ^ b, carry: a & b    
return b = 0?  a : sum((a ^ b), (a & b) << 1)       
[415](https://github.com/junzhiwu/LeetCodeJava/wiki/Math-Problems#m1)
### 67. Add Binary             
_input_: two binary strings                            
_output_: return their sum (also a binary string).                            
**method**: add each digit from right to left                   
update sum and carry of sum of a1 = aDigit or 0,  b1 = bDigit or 0,  c (carry)                                
sum: (a1 + b1 + c) % 2 + "" or (char) ('0' + a1 ^ b1 ^ c)                 
carry c: (a1 + b1 + c) / 2 or (a1 & b1) | (a1 & c) | (b1 & c) or (a1 & b1) ^ (a1 & c) ^ (b1 & c)                    
i. while one of a, b, c is 1, iterate two strings and append result to StringBuilder then reverse the result                 
ii. change the char Array of longer string and return (carry == 1 ? "1" : "") + new String(array)                                    

**Multiplication of Two Integers**          
_input_: two integers a and b,      
_output_:product of a and b, you are not allowed to use the operator + and -,* and /        
**method 1**: calculate sum(a, result) b times       
result = 0, result = sum(a, result) repeat b times: O(2^n) time       
**method 2**: shift and add: for each set bit (ith bit) in b, calculate sum(result, a << i)      
```
 while (b != 0) 
       if ((b & 1) != 0) result = sum(result,a);
       a <<= 1
       b >>>= 1 
```
**Subtract of Two Integers**         
_input_: two integers a and b,        
_output_:subtract of a from b, you are not allowed to use the operator + and -.         
**method 1**: getSubtract(a,b) = getSubtract(borrowed subtract, borrow <<1)         
borrowed subtract = a ^ b ( 1-0 = 0-1 = 1, 1-1 = 0-0 =0)         
borrow = ~a & b, only a = 0 & b = 1 需要借位          
**method 1**: getSubtract(a,b) = getSum(a, -b) = getSum(a, getSum(~b, 1))                 

return b = 0?  a : sum((a ^ b), (a & b) << 1)       

### 29 Division of Two Integers        
_input_: two integers a and b,      
_output_: a / b         
_corner case_: b == 0, a == negative infinity and b  = -1           
**method 1**: subtract b from a until what remains is less than a, number of quotient is a / b           
worst case: a = 2 ^ 31, b = 1, 2 ^ 31 - 1 time                  
**method 2**: calculate the largest k that subtract 2^k*y <=x subtract 2^k*y from x, add 2^k to quotient   
then reversely/iteratively find division of x - 2 ^ k * y  and y, find k by increasing from 1         
**method 3**: improve method 2 by find k in decreasing order (from 31 down)        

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
### 231/326/342.Is power of n (2,3,4)              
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
 
<a name="b3" />    

## Find specific number          
### 169. Majority Element       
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

### 389. Find the Difference           
_input_:  two strings s and t          
_output_: find the letter that was added in t.             
_corner case_:  null input or input size <= 1 —> return (do nothing)          
_constraint and assumption_: String t is generated by random shuffling string s and then add one more letter at a random position.            
**method 1**: use hash map O(n) time and O(c) space        
**method 2**: use hash set O(n) time and O(c) space        
**method 3**: use count array O(n) time and O(c) space        
**method 4**: use xor O(n) time and O(1) space         
**method 5**: use difference of sum of two arrays O(n) time and O(1) space               

### 268. Missing Number     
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

### 318. Maximum Product of Word Lengths
_input_: a string array words
_output_: the maximum value of length(word[i]) * length(word[j]) where the two words do not share common letters.               
_assumption_: You may assume that each word will contain only lower case letters.        
_corner case_: If no such two words exist, return 0.        
**essence**: we are going to use the word length very frequently and compare the letters of two words to check whether they have some letters in common
**method 1**: use lookup table of bitMap and word length for each word:  O(nk + n^2) time and O(1) space 
pre store the length of each word (reducing the frequently measuring process)
pre store the bitMap of each word as map | (1 << (c - 'a')), since 26 < 32, we can check no common by & operation               


<a name="b4" />    
     
## count bits          
### 191 Number of 1 bits     
_input_: an unsigned integer      
_output_: the number of '1' bits in the input       
**method 1**: use library: Integer.bitcount(num)       
**method 2**: check every bit of num (n & 1, n >>>= 1)       
**method 3**: drop the lowest set bit of num  (n &= (n - 1))    
   
### 461. Hamming Distance     
_input_: two integers x and y         
_output_: the number of positions at which the corresponding bits are different.         
countBit(x ^ y)         
    
### 477. Total Hamming Distance
_input_: an integer array nums       
_output_: the total Hamming distance between all pairs of the given numbers.           
**method 1**: brute force: for each pair calculate the hamming distance then return the sum      
O(n^2) time and O(1) space (TLE)                  
**method 2**: bit map O(n) time and O(1) space       
given i ∈[0, 31], suppose that [count] numbers have ith bit set, and (len - [count]) numbers have the ith bit not set. Then [count] * (len - [count]) pairs will have ith bit set after XOR operation. (xor for same value is 0)          

### 187. Repeated DNA Sequences Add to List
_input_: a String s         
_output_: all the 10-letter-long sequences (substrings) that occur more than once in a DNA molecule.
Example: s = "AAAAACCCCCAAAAACCCCCCAAAAAGGGTTT" => ["AAAAACCCCC", "CCCCCAAAAA"]     
**analysis**: the subsequence only contains 4 characters, we can map it into 4 bits, hash the 10char-subsequence as the 40-bits sections.          
**method 1**: use two sets and a charMap 
set sequences is used to check repeated sequence       
set repeated sequences is used to avoid adding same section into result (repeat more than 2 times)     
charMap char[26] map is used to map character to value of 0 - 3
```
int[] map = new int[26], set<Integer> sequences, repeatSequences
map['C' - 'A'] = 1, map['G' - 'A'] = 2, map['T' - 'A'] = 3;
for (int i = 0; i <= s.length() - 10; i++) 
    int v = 0;
    for (int j = i; j < i + 10; j++) 
        v <<= 2; //4 bits
        v |= map[s.charAt(j) - 'A'];
    if (!sequences.add(v) && repeatSequences.add(v)) 
        result.add(s.substring(i, i + 10));
return result;
```      
**method 2**: use hash     
```
int len = s.length(), hashKey = 0;
List<String> result = new LinkedList<String>();
if (len < 10)  return result;
char[] keyMap = new char[1<<21];
for (int i = 0; i < 9; i++) 
    hashKey = (hashKey << 2) | (s.charAt(i) - 'A' + 1) % 5;
for (int i = 9; i < len; i++) 
    hashKey = (hashKey << 2 | (s.charAt(i) - 'A' + 1) % 5) & 0xfffff;
    if (keyMap[hashKey]++ == 1) //only add to result once
        result.add(s.substring(i - 9, i + 1));
return result;      
```      
But the above solution can be invalid when repeated sequence appears too many times        
**method 3**: use two sets: hashSet<String> sequences and repeatSequences        
```
for (int i = 0; i <= s.length() - 10; i++) 
     String sequence = s.substring(i, i + 10);
     if (!sequences.add(sequence) && repeatSequences.add(sequence)) 
         result.add(sequence);
```

### 338. Counting Bits     
_input_: a non-negative integer number num     
_output_: For every number i in the range 0 ≤ i ≤ num calculate the number of 1's in their binary representation and return them as an array.       
**method 1**: brute force, for each i count the number of bit O(n*k) time and O(1) space                
**method 2**: recursion relation: res[i] = res[i - largestPowerOf2] + 1 (the highest bit that is 1)      
res[i + b] = res[i] + 1. b = 2 ^ m > x   
**method 3**: recursion relation: result[i] = result[i >> 1] + LSB = result[i >> 1] + (i & 1)        
**method 4**: recursion relation: result[i] = result[i & (i - 1)] + 1 (last set bit)        

### Find the largest Power of 2 for number n      
changing all right bits to 1: N |= (N >> 1), N |= (N >> 2) ... N |= (N >> 16), return (N + 1) >> 1;

<a name="b5" />    
          
## reverse and swap bits          
### 190. Reverse Bits       
_input_: 32 bits unsigned integer.       
_output_: return the number with reversed bit     
e.g.:  00000010100101000001111010011100 -> 00111001011110000010100101000000       
_subproblem_: swap bit at indices of i and j           
_solution to subproblem_:        
1 brute force: use bit mask to extract the ith bit and jth bits, saving them to local variables. Write the saved jth bit to index i and the saved ith bit to index j, using a combination of bitmasks and bitwise operation      
2 improvement: first check whether the bit at indices i and j are different or not, if so, the swapping is transformed to flip each bit (^ 1).       
*_perform once_*:        
**method 1**: reversely add the bit then left shift:       
```
result = 0
for i = 0 to 31 
     result = (result << 1) | (n & 1); // | = +
return result 
```
**method 2**: use bit mask and shift     
```
bitMask = 1 << 31, result = 0;
for (int i = 0; i < 32; i++, bitMask >>>= 1, n >>>= 1) {
    if ((n & 1) == 1)  result |= bitMask;
return result;
```
```
bitMask = 1, result = 0;
for (int i = 0; i < 32; i++, bitMask <<= 1, result <<= 1) {
    if ((n & bitMask) != 0)  result |= 1;
return result;
```
**method 2**: swap bits at two end        
iterate through 16 least significant bits of the input and swap each with the corresponding most significant bit          
```
reverseBit (n)
   for (int i = 0; i < 16; i++) 
      n = swap(n, i, 32 - 1 - i);
   return n;

swap (int n, i, j) //swap ith bit with jth bit if they are different 
   if ((x >>> i) & 1) != (x >>> j) & 1))//extract the ith bit    
      bitMask =  (1 << i)|(1 << j)
      flip bit: n ^= bitMask  
   return x
```
**method 3**: divide and conquer       
```
reverse 16 bits: n = (n >>> 16) | (n << 16）      
get first 8 bits(11111111-00000000-11111111-00000000-11111111-00000000-11111111-00000000: ff00ff00          
get second 8 bits(00000000-11111111-00000000-11111111-00000000-11111111-00000000-11111111: 00ff00ff       
reverse 8 bits: n = ((n & 0xff00ff00) >>> 8) | ((n & 0x00ff00ff) << 8)     
get first 4 bits(11110000-11110000-11110000-11110000-11110000-11110000-11110000-11110000: f0f0f0f0         
get first 4 bits(00001111-00001111-00001111-00001111-00001111-00001111-00001111-00001111: 0f0f0f0f       
reverse 4 bits: n = ((n & 0xf0f0f0f0) >>> 4) | ((n & 0x0f0f0f0f) << 4)        
get first 2 bits(11001100-11001100-11001100-11001100-11001100-11001100-11001100-11001100: cccccccc         
get first 2 bits(00110011-00110011-00110011-00110011-00110011-00110011-00110011-00110011: 33333333        
reverse 2 bits: n = ((n & 0xcccccccc) >>> 2) | ((n & 0x33333333) << 2)        
get first 1 bit(10101010-10101010-10101010-10101010-10101010-10101010-10101010-10101010: aaaaaaaa          
get first 1 bit(01010101-01010101-01010101-01010101-01010101-01010101-01010101-01010101: 55555555        
reverse 1 bit: n = ((n & 0xaaaaaaaa) >>> 1) | ((n & 0x55555555) << 1)        
```
 
**method 4**  Divide an int into 4 bytes and reverse each byte then combine into an int. For each byte, we can use cache (hashmap)to improve performance (O(1) time to search the reverse of a byte 8 bit)      
```
bytes[i] = (byte)((n >>> 8 * i) & 0xFF);
for i = 0 to 3  //get each byte
     bytes[i] = (byte)((n >>> 8 * i) & 0xFF);
int result = 0;
for (int i = 0; i < 4; i++)
     result = (result <<= 8) | reverseByte(bytes[i]); // reverse per byte

reverseByte(byte b)
if map.containsKey(b) return map.get(b)
else 
    value = 0
    for (i = 0 to 7
       value = (value << 1) | ((b <<< i) & 1)
    return value
```
**method 5**: if we need to perform many reverses, 
build an array based lookup-table A: for every 8-bit number y, A[y] holds the bit-reversal of y.      
```
int[] precomputedReverse = new int[(1 << 16)];
preCompute(precomputedReverse);
int MASK_SIZE = 8;
int BIT_MASK = 0xFF;
return precomputedReverse[x & BIT_MASK] << (3 * MASK_SIZE)
      | precomputedReverse[(x >>> MASK_SIZE) & BIT_MASK] << (2 * MASK_SIZE)
      | precomputedReverse[(x >>> (2 * MASK_SIZE)) & BIT_MASK] << MASK_SIZE
      | precomputedReverse[(x >>> (3 * MASK_SIZE)) & BIT_MASK]; 
```

<a name="b6" />    
          
## bit mask         
### 201. Bitwise AND of Numbers Range         
_input_: two integers m and n      
_output_: the bitwise AND of all numbers in range [m,n]         
_essence_: find the maximum left common digits     
**method 1**: find the left common digits using right shift, then left shift back     
1 first count the shift number then shift back     
2 get the shift result, then multiply the common digit result        
3 recursion: return m < n ? f(m >> 1, n >> 1) << 1 : m        
**method 2**: remove the lowest significant bit until the result < m       
while (m < n) n &= (n - 1)     
**method 3**: find the leftmost common digit and make bitMask        
```
bitMask = 0xffffffff 
while ((m & bitMask) != (n & bitMask)) bitMask <<= 1        
return bitMask & n       
```
           
### 9. Palindrome Number         
_input_: an integer i       
_output_: whether it is a palindrome         
_essence_: check if it is the same as the reversed number or reverse half        
_corner case_: the negative number or num % 10 == 0 (num != 0) -> false               
**method 1**: compare bits at the two ends check if they are equal        
msbMask = pow(10, (int) floor(log10(x)))       
while (x > 0) check if x % 10 == x / msbMask, iteration: x %= msbMask, x /= 10, msbMask /= 100          
**method 2**: reverse the second half of the input (half the input that first half <= second half)       
return 1stHalf == 2ndHalf or 1stHalf == 2ndHalf / 10              
**method 3**: reverse the whole input and check if it equals the input         

### 397 Integer Replacement           
_input_: a positive integer n         
_output_:  minimum number of replacements needed for n to become 1            
_assumptions_: operations are allowed below:        
If n is even, replace n with n/2.         
If n is odd, you can replace n with either n + 1 or n - 1.        
_try and error_:
i. known: we can remove the LSB only if it's zero (even number).          
ii. to reach 1 as fast as possible: removing digits is the best way => even numbers are better than odd.        
iii. for odd numbers,   
> a. remove as many 1's as possible to increase the evenness of the number.        
contra example: 11111 -> 11110 -> 1111 -> 1110 -> 111 -> 110 -> 11 -> 10 -> 1          
the better way: 11111 -> 100000 -> 10000 -> 1000 -> 100 -> 10 -> 1         
b. remove as many 1's as possible, doing +1 in the case of number + 1 has only 1 bit set?          
contra example: 11 -> 10 -> 1 is better than 11 -> 100 -> 10 -> 1.         
c. the right logic is:           
If n is even, right shift it.         
If n = 3 or n - 1 has set bit (1) < n + 1, decrement n.        
otherwise: inncrement n.         
**method 1**: if n is even, right shift, if n is odd, compare set bit count of n - 1 and n + 1, choose smaller one           
**method 2**: bitCount for each iteration can be improved by checking the last two digits.           
if a number ends with 01 or n = 3, then certainly decrementing is the way to go.          
if it ends with 11, n++ is at least as good as n-- (*011 -> *010 / *100) and even better (>= 3 ones).          
**method 3**: recursion        
base case: 1:0, 3: 2          
recursive calls: Integer.MAX_VALUE: 2 + f((n >> 1) + 1), even: 1 + f(n >> 1),         
odd: trailingOnesNum > 1 ? 1 + f(n + 1) : 1 + f(n - 1)       

### 476. Number Complement         
_input_: a positive integer                        
_output_: its complement number.       
_note_:       
The complement strategy is to flip the bits of its binary representation.           
The given integer is guaranteed to fit within the range of a 32-bit signed integer.         
You could assume no leading zero bit in the integer’s binary representation          
**method 1**: num ^ (1 << (highest set bit pos + 1) - 1)          
**method 2**: ~num + (1 << (highest set bit pos + 1))      
**method 3**: ~num & (1 << (highest set bit pos) - 1)     
**method 4**: changing all right bits to 1             
N = num, N |= (N >> 1), N |= (N >> 2) ... N |= (N >> 16), return N ^ num           
find the highest bit: int i = 31, while ((num & (1 << i)) == 0) i--        
make all right bit set: int mask = 1, while (N > 0) mask <<= 1, mask |= 1, N >>>= 1, return num ^ mask       

 
   
      