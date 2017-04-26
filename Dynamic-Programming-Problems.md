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