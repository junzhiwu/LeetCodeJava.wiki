> * conversion between different bases        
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
check if the current bit is digit? get the numeric value: return 0                                   
or while (isdigit(consecutive characters)) for the following characters:
iii. leading zeros(default result = 0)      
iv. if the number > maxdivide10 or (number = maxdivide10 and current digit = 8) return min/max       
return sigh * number                    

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