- [conversion between different bases ](#b1)         
- [change positions](#b2)         
- [word pattern](#b3) 

<a name="b1" />        

## conversion between different bases            
convert number in base b1 to integer using a sequence of multiply and adds        
convert integer to number in base b2 using a sequence of modulus and division operations          
> * converison algorithm is in terms of smaller similar problems: implement it using recursion                 
> * consideration for problems of String to number conversion              
i. space       
ii. digit, letter or other symbols       
iii. sign (only appear once in the front of digit)         
iv. the value is out of the scope of integer, return Integer.MAX_VALUE or Integer.MIN_VALUE                      
v. if the input is not valid or the input is empty, return 0          

### 8. String to Integer       
_input_: Implement atoi to convert a string to an integer.        
Notes: You are responsible for gathering all the input requirements up front.          
_assumption and constraints_:         
i. first discards as many whitespace characters as necessary until the first non-whitespace character is found.        
ii.starting from this character takes an optional initial plus or minus sign followed by as many numerical digits as possible and interprets them as a numerical value.         
iii. The string can contain additional characters after those that form the integral number, which is ignored and have no effect on the behavior of this function.         
iv. If the first sequence of non-whitespace characters in str is not a valid integral number, or if no such sequence exists because either str is empty or it contains only whitespace characters, no conversion is performed.            
v. If no valid conversion could be performed, a zero value is returned. If the correct value is out of the range of representable values, INT_MAX (2147483647) or INT_MIN (-2147483648) is returned.     
   
**method 1**:        
i. first trim the head and tail whitespaces       
ii. store the first sign bit and convert it to 1 or -1 
check if the current bit is digit                       
while (i < len && str[i] >= '0' && str[i] <= '9' or while (i < len && Character.isdigit(str[i]))           
get the numeric value: Characters.getNumericValue(digit) or digit - '0'          
iii. leading zeros(default result = 0)      
iv. if the number > maxdivide10 or (number = maxdivide10 and current digit = 8) return min/max       
return sigh * number                    

### 13. Roman to Integer           
_input_: a Roman numeral         
_output_: convert it to an integer.           
_constraints and assumptions_: Input is guaranteed to be within the range from 1 to 3999.       
_essence_: 1. map char to integer: I = 1, V = 5, X = 10, L = 50, C = 100, D = 500, M = 1,000          
**method 1**: result += map.get(s.charAt(i)) except 6 cases:          
I placed before V or X indicates 1 less, so 4 is IV (1 less than 5) and nine is IX (1 less than 10)         
X placed before L or C indicates 10 less, so 40 is XL (10 less than 50) and ninety is XC (10 less than a 100)         
C placed before D or M indicates a 100 less, so 400 is CD (100 less than 500) and 900 is CM (100 less than 1000)          
**method 2**: solve the rule, check if the continuing two chars are in the below situation          
s.charAt[i] < s.charAt[i+1] if so result should MINUS a[s.charAt[i] -‘A’]          
else (including last digit) result should add a[s.charAt[i] -‘A’]          
solutions:  O(n) time and O(c) space         
use hash map or char array        
**method 3**:  add the current number, if the number > it previous, reduce twice the current value           

### 12 Integer to Roman           
_input_: an integer          
_output_: convert it to a roman numeral          
_constraints and assumptions_: Input is guaranteed to be within the range from 1 to 3999.        
_essence_: I = 1, V = 5, X = 10, L = 50, C = 100, D = 500, M = 1,000                   
**method 1**: every digit 1,10,100,1000 has a mapping use array                     
     String M[] = {"", "M", "MM", "MMM"};          
     String C[] = {"", "C", "CC", "CCC", "CD", "D", "DC", "DCC", "DCCC", "CM"};          
     String X[] = {"", "X", "XX", "XXX", "XL", "L", "LX", "LXX", "LXXX", "XC"};          
     String I[] = {"", "I", "II", "III", "IV", "V", "VI", "VII", "VIII", "IX”};          
**method 2**:Map every different permutation of roman to number, I, IV, V, IX, X, XL, L, XC, C, CD, D, CM, M            
decrease from largest to smallest      
```
for int i = 0 up to len - 1 // Type t:Type.values()
   while (nums >= value[i]) // nums >= t.value
        nums -= value[i];   // nums -= t.value
        sb.append(strs[i])  // sb.append(t)  
```   
i. use array to map char to value         
values = {1000,900,500,400,100,90,50,40,10,9,5,4,1};          
strs = {"M","CM","D","CD","C","XC","L","XL","X","IX","V","IV","I"};           
ii. use enum        
```
public enum Type{
    M(1000),CM(900),D(500),CD(400),C(100),XC(90),L(50),XL(40),X(10),IX(9),V(5),IV(4),I(1);
    private final int value;
    Type(int value){
        this.value = value;
    }
};
```      

### 168. Excel Sheet Column Title         
_input_: a positive integer              
_output_: its corresponding column title as appear in an Excel sheet (A -> 1)                       
_essence_: conversion the positive number from base 10 to base 26 and change it to upper case character                       
**method**: for each digit from lsb to msb, convert it to Excel letter        
since 1 -> 'A', we need to minus 1 before conversion sb.append((char) ('A' + (--n)%26))                
i. use StringBuilder append then reverse and convert to string  sb.reverse().toString()                 
ii. insert each digit into the first position, sb.insert(0, c)           
iii. use recursion: return n == 0? "" : f(--n / 26) + (char)('A' + (n % 26))          

###  171. Excel Sheet Column Number         
_input_: a column title as appear in an Excel sheet (string)      
_output_: its corresponding column number (1 -> 26)                     
_essence_: conversion the positive number from base 26 to base 10                          
**method 1**: for each digit from msb to lsb, convert it to number of base 10         
for each character, result = result * 26 + c - 'A' + 1        
**method 2**: use power of 26       
for i = 0 up to len - 1 result += pow(26, len - 1 - i) * (s.charAt(i) - 1 + 'A')        

### 504. Base 7        
_input_: an integer       
_output_: its base 7 string representation.          
_example_: 100 -> 202; -7 -> -10
_essence_: change the base from 10 to 7, if the input is negative, add - to the result        
**method 1**: use StringBuilder to append each converted digit from lsb to msb, then reverse        
**method 2**: use StringBuilder to insert each converted digit to the first posiiton        
**method 3**: use string concatenation +, recursion        
if number < 0 return "-" + f(-number)       
if number < 7 return number + ""       
return f(number / 7) + number % 7          
**method 4** use java libarary       
return Integer.toString(Integer.parseInt(num + "", 10), 7);         
return Integer.toString(num, 7);         

### 405 Convert a Number to Hexadecimal        
_input_: an integer        
_output_: convert it to hexadecimal.         
_constraints_: For negative integer, two’s complement method is used.          
_assumptions_:       
All letters in hexadecimal (a-f) must be in lowercase.        
The hexadecimal string must not contain extra leading 0s. If the number is zero, it is represented by a single  
zero character '0'; otherwise, the first character in the hexadecimal string will not be the zero character.        
The given number is guaranteed to fit within the range of a 32-bit signed integer.           
You must not use any method provided by the library which converts/formats the number to hex directly.          
**method 1**: convert every four bits, use string[15] -> "0" - "f"            
**method 2**: convert every four bits & 15 (0xf) and use conditional assignment           
StringBuilder append, reverse and convert to string         
StringBuilder insert in the first position           
     

<a name="b2" />        

## String encode-change positions         
### 6. ZigZag Conversion          
_input_: a string          
_output_: written in a zigzag pattern on a given number of rows         
**find the rule**:  
```      
r = 1 
0   1   2   3   4   5   6   7   8   9   A   B   C   D   E   F   G   H        
r = 2
0   2   4   6   8   A   C   E   G        
1   3   5   7   9   B   D   F   H         
r = 3
0       4       8       C       G        i + 【patternSize】
1   3   5   7   9   B   D   F   H       【3 = 4 - 1, 7 = 8 - i】
2       6       A       E 
r = 4
0       6       C                       i + 【patternSize】
1   5   7   B   D   H                  【5 = 6 - 1, B = C - i】
2   4   8   A   E   G                  【4 = 6 - 2, A = C - i】
3       9       F
```
rule: first and last row, each number is apart a pattern size;         
minimum repeat pattern size: 2 * r - 2 if (r > 1)     
The pattern has two columns, for the second column there is missing element on the first and last row        
```java
if row# = 1 return s
pattersize = 2 * row# - 2   
for (i = 0 up to row#) {
   for (j = i; j += patternSize; j < s.length()) {
      result.add(s.charAt(j));
      if (i is not first or last row) {
         index = (j - i + patternSize) - i // 下一个整数倍patternSize - i
         if index < s.length result.add(s.charAt(index))
      }
   }
}
```           
### 7. Reverse Integer                      
_input_: an integer          
_output_: Reverse digits of an integer.           
**questions to ask before coding**:          
If the integer's last digit is 0, what should the output be? ie, cases such as 10, 100.           
Did you notice that the reversed integer might overflow? Assume the input is a 32-bit integer, then the reverse of 1000000003 overflows. How should you handle such cases?         
**assumptions**: Assume that your function returns 0 when the reversed integer overflows.           
**overflow**: Integer has 32 bits【-2147483648～2147483647】, if input is 1000000009, after reverse it overflow           
**method 1**: use long to avoid overflow, each time after reversing a digit check if the value is overflow        
**method 2**: each time before reversing next digit, check if abs(tempResult) > Integer.MAX_VALUE / 10         
To check for overflow/underflow, we could check if result > 214748364 or ret < –214748364 before multiplying by 10. On the other hand, we do not need to check if ret == 214748364, why? （214748364 即为 INT_MAX / 10）          
because the input is an integer [-2147483648～2147483647]，the first bit can only be 1 or 2，which means the last bit of result is 1 or 2，if input are 2147483641 or 2147483642, after reversing the results are 1463847412 and 2463847412 (overflow), when temp result if 214748364, the input can only be 1463847412 (won't cause overflow)               
**method 3**: use long to get the reverse, check if the result is > MAX or < MIN          
**method 4**: if appending another reverse bit, tempResult will overflow => check tmpResult / 10 = lastTmpResult              

### 38. Count and Say       
The count-and-say sequence is the sequence of integers with the first five terms as follows:              
```
1.     1
2.     11
3.     21
4.     1211
5.     111221
1 is read off as "one 1" or 11.
11 is read off as "two 1s" or 21.
21 is read off as "one 2, then one 1" or 1211.
```
_input_: an integer n        
_output_: the nth term of the count-and-say sequence.               
_Note_: Each term of the sequence of integers will be represented as a string.              
**method**: repeat n times, the current result depends on the last result
for each digit, count the consecutive number and write count + digit for next iteration         

### 271 Encode and Decode Strings           
encode add split char and string information (length)         

<a name="b3" />        

## word pattern problems       
### 205. Isomorphic Strings         
_input_: two strings s and t,           
_output_: determine if they are isomorphic.          
_definition_: Two strings are isomorphic if the characters in s can be replaced to get t.          
_assumption_: All occurrences of a character must be replaced with another character while preserving the order of characters. No two characters may map to the same character but a character may map to itself.           


        

