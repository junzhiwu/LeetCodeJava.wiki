### 191 Number of 1 bits     
_input_: an unsigned integer      
_output_: the number of '1' bits in the input       
**method 1**: use library: Integer.bitcount(num)       
**method 2**: check every bit of num (n & 1, n >>>= 1)       
**method 3**: drop the lowest set bit of num  (n &= (n - 1))       

### 338. Counting Bits     
_input_: a non-negative integer number num     
_output_: For every number i in the range 0 ≤ i ≤ num calculate the number of 1's in their binary representation and return them as an array.       
**method 1**: brute force, for each i count the number of bit O(n*k) time and O(1) space                
**method 2**: recursion relation: res[i] = res[i - largestPowerOf2] + 1 (the highest bit that is 1)      
**method 3**: recursion relation: result[i] = result[i >> 1] + LSB = result[i >> 1] + (i & 1)           

### 190 Reverse Bits       
_input_: 32 bits unsigned integer.       
_output_: return the number with reversed bit     
e.g.:  00000010100101000001111010011100 -> 00111001011110000010100101000000       
_subproblem_: swap bit at indices of i and j              
      