### 58 Length Of LastWord           
_input_: a string s consists of upper/lower-case alphabets and empty space characters ' '           
_output_: return the length of the last word in the string.             
_assumption_: If the last word does not exist, return 0.           
_Note_: A word is defined as a character sequence consists of non-space characters only.            
**method 1**: iterate the string, if met a ' ' after a letter, reset count = 1         
**method 2**: only check last word, iterate from right to left, skip all whitespace until a letter, count         
**method 3**: trim all the trailing (and leading) whitespace, return len - lastIndexOf(' ') - 1             

