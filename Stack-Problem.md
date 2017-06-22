- [parentheses problem](#s1)
- [calculation problems](#s2)
- [boundary problems](#s3)

<a name="s1" />    
     
## parentheses problem                
### 20: Valid Parentheses    
_input_: String s     
_output_: whether s is a valid parenthesis      
_essence_: check if a left parenthesis appears before a right parenthesis     
**method 1**: use stack to push when met left parenthesis, else     
if the stack is empty or the current char and last peeked char do not match, return false      
**method 2**: if we met left parenthesis, we push the matched right parenthesis, 
if we met right parenthesis, we check if the stack is empty or the current char and last peeked char are the same   
**implementation**:      
1 use switch to the 3 cases of ()[]{},   
2 use char array to replace stack and use index to simulate the push and pop operation     
  
### 32. Longest Valid Parentheses     
_input_: a string s       
_output_:  the length of the longest valid (well-formed) parentheses substring.      
_essence_: the string containing just the characters '(' and ')'      
**method 0**: brute force O(n^3) time and O(n) space     
for each substring (O(n^2) time) check if it's valid O(n) using stack        
**method 1**: brute force O(n^2) time and O(1) space    
for each char as a left end, we check the longest valid parentheses substring and update     
record the left and right parenthesis number, if left < right, not valid   
**method 2**: use stacks O(n) time and O(n) space       
use a stack to store index of both ')" and '(', first position of ')' is -1 (used for get the length)          
```
when we find a “pair”, peek symbol is ( and current symbol is )
   pop the (, update maxLen with i - peekIndex       
otherwise push into stack  
```     
**improve**: 
use a “lastParentheseBegin” to store the latest unmatched ')' position, initially -1       
a stack [or array] to store ‘(‘ index only       
```
if met (, push the index 
if met ),
    if stack is empty, lastParentheseBegin = i
    else 
        pop the last ( if it exist
        if current stack is not empty, update maxLen with current length (i - peekIndex)
        else update maxLen with i - lastParentheseBegin
```
**improve**: stack to store the count of valid parenthesis )'s count      
```
count = 0, result = 0
for i = 0 to s.length() - 1
   if (s.charAt(i) == '(') { //met (
         stk.push(count);
         count = 0;
   } else if (!stack.isEmpty()) {//met ) and stack is not empty
         count += 1 + stack.pop();
         result = Math.max(result, count);
   } else {
         count = 0;
   }
return result * 2
```
**method 3**: use dynamic programming, O(n) time and O(n) space
```
int[] maxLen store the current max length of consecutive valid parentheses end at each index i      
all index of ( points indicate 0
start from the second symbol (index = 1)
if current is ) and last is (,
    if the current pair contains the first two symbol (i < 2), maxLen[i] = 2, ( position is always 0
    else  // before the pair there is another symbol (i >= 2),
        maxLen[i] = max[i - 2]  + 2
    update curMaxLen if maxLen[i] is larger
elif current is ) and last is ), 
   //check the position before the current longest valid parentheses, whose end position is i - 1
   startIndex = i - 1 - maxLen[i - 1]
   if startIndex exist (>= 0) and s.charAt(startIndex) = (
        if startIndex - 1 exist and s.charAt(startIndex -1) = (
            maxLen[i] = maxLen[i - 1] + 2 + maxLen[startIndex - 1]
        else maxLen[i] = maxLen[i - 1] + 2
   update curMaxLen if maxLen[i] is larger
```
**method 4**: scan two times O(n) time and O(1) spaces   
from left to right then from right to left          
each time when we met a (, left ++, when we met ), right++        
[L] if left < right, reset left = right = 0, else if left = right, we have match substring, update maxLen       
[R] if right < left, reset left = right = 0, else if left = right, we have match substring, update maxLen
there is a situation that the left valid parentheses' count is less than right 

### 71. Simplify Path
_input_:  Given an absolute path for a file (Unix-style), simplify it.         
_output_: the simplified absolute path                  
_example_:            
path = "/home/", => "/home"         
path = "/a/./b/../../c/", => "/c"         
**Corner Cases**:         
Did you consider the case where path = "/../"? In this case, you should return "/".         
Another corner case is the path might contain multiple slashes '/' together, such as "/home//foo/".         
In this case, you should ignore redundant slashes and return "/home/foo".         
if the simplified path is empty, return "/"               
_essence and subproblems_: trim and iterate the string s in path.split("/")            
**simplify path using a stack**  O(n) time and O(n) space                            
if s.equals("..") and stack is not empty, pop the stack once                
if s is an nonempty string and not ".", push into the stack                  
**simplify path using two pointers**: use index from right to left to iterate string in splitted array                
**reverse the result**: each time pop one valid string str and add "/" before that => "/str"                 
i. use another stack, ii. use the current deque (two end)                 
iii. use the descendingIterator of the stack,                 
iv. insert at 0th position of stringBuilder or reverse the result                    
**follow up**: absolute path and relative path                 
```
first check if input starts with "/", if so stack.addFirst("/")           
iterate string str in input.split("/")        
   if str.equals("..")         
       if stack.peek.equals("/") go up root error       
       else if !stack.isEmpty(), pop stack       
   else if !str.equals(".") and !str.equals("") (or !str.isEmpty())        
       stack.push(str) 
StringBuilder result = new StringBuilder();
if (!stack.isEmpty()) {
   Iterator<String> it = stack.descendingIterator();
   String pre = it.next();
   result.append(pre);
   while (it.hasNext()) {
       if (!pre.equals("/")) result.append("/");
           pre = it.next();
           result.append(pre);
        }
   }
   return result.toString();
```
<a name="s2" />   


## Calculation Problems             
### 150. Evaluate Reverse Polish Notation            
_input_: an array of strings          
_output_: Evaluate the value of an arithmetic expression in Reverse Polish Notation.
_assumption_: Valid operators are +, -, *, /. Each operand may be an integer or another expression.         
**method 1**: tmpResult<Integer> stack + assume strings are "+-*/" or numbers           
switch the current string, if the string is one of the four operators, pop two numbers and push the result         
if the string is not an operator (default), convert the string to its integer value and push into the stack          
**method 2**: tmpResult<Integer> stack + assume strings contain other invalid operands or operators                   
if the string is of length 1 and "+-*/".contains(str)          
switch the current string, pop two numbers and push the result (throw exception of divide 0)                
if the string is not an operator (default), convert the string to its integer value and push into the stack          
**method 3**: use an integer array with index to simulate the stack               

  
<a name="s3" />   

## boundary problems       
### 84.  Largest Rectangle in Histogram   
_input_:  non-negative integer array, each is a histogram's bar height   
_output_: the area of largest rectangle in the histogram    
_essence_: find the boundary of the rectangle and update the maximum area    
**note**: when the current height is smaller than the peeked value, we need to update the value      
**method 1**: brute force O(n^2) time and O(n) space     
for each number as a height, search and record the left and right end that constrain all the histogram >= height     
then compute all the areas and get the maximum area      
**method 2**: stack to record the left boundary (index of array)    
if the current height is smaller the last one, we get the right boundary r, we need to compare all the areas with right boundary r and the left boundary (0 if stack is empty or last height), and update the current max area until the stack is empty or the peak height is larger than the current height     
offer the current height

### 42.  Trapping Rain Water   
_input_:  non-negative integer array, each is a brick with height and width of 1 
_output_: the area constrained by the bar that could trap water
_essence_: find the left and right boundary of a container    
**note**: when the current height is larger than the peeked value, we need to update the value      
**method 1**:  stack to record the left boundary (index of array)   
if the current height is larger the last one, we get the right boundary r, we need to calculate the volume     
  if the stack is empty, no left boundary, the volume is 0      
  else: height = min(peekHight, curHeight) - pollLastHeight, width = rightIndex - 1 - leftIndex    
then push the current height into increment the    
