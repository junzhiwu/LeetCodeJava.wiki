### 191 Number of 1 bits     
_input_: an unsigned integer      
_output_: the number of '1' bits in the input       
**method 1**: use library: Integer.bitcount(num)       
**method 2**: check every bit of num (n & 1, n >>>= 1)       
**method 3**: drop the lowest set bit of num  (n &= (n - 1))       


      