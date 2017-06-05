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
