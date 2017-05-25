>**swap bit**         
used for: reverse bit (divide and conquer (16, 8, 4, 2, 1) or symmetrically swap bits at two ends         
find the closest integer with the same bit set number: swap two rightmost consecutive bits that differ            
**bit map**      
integer: 32 bits, apply a function on each of the bit        
major element: find the bit in 32 bits with count > n/2          
total hamming distance: count the number with ith bit set as m, result += m * (len - m)         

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

But the above solution can be invalid when repeated sequence appears too many times
**method 2**: use hashMap<Integer, Integer> map to replace char[] keyMap[1<<21]here.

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

### 190 Reverse Bits       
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
           

    
      