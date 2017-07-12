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
### 224. Basic Calculator             
### 227. Basic Calculator II              
implement a basic calculator to evaluate a simple expression string.            
The expression string contains only non-negative integers, +, -, *, / operators and empty spaces.                
The integer division **should truncate toward zero**.             
You may assume that** the given expression is always valid**              
**method 1**: two stacks for op and nums respectively.           
```java   
for (int i = 0, i < s.length())
    if s[i] is white spaces: i++, continue         
    if meet a digit, 
        save i as b (begin index), 
        update i until s[i] is not digit, push(s.substring(b, i) into nums          
    else // meet a lower operator 
        while (cur < op.peek) //isLowerPrecedence(cur, peek), isLower: - : [+, -] *: [+, -, /]; /:[+, -, *, /]            
             calculate(op.pop, nums.pop, nums.pop) //calculate(op, v1, v2)
             push result into nums                
        op.offer(s[i++])
while (op.isNotEmpty()) // do not forget the lower precedence operator  
    nums.push(calculate(op.pop, nums.pop, nums.pop)
return nums.pop
```            
**method 2**: use one stack for numbers           
each time push the current result into result (make all pushed numbers as +number), then accumulate all numbers           
use result, tmpNum to store result and tmpResult, op to store **last operator** to operate current number                     
**trick**: **default sign is + for the first number**, **s.concat('x') to make the last operator is processed **            
```java
result = number = 0, op = '+'
iterate current char c after string concat("x")
if (c is digit) get the tmpNum = tmpNum * 10 + c - '0'      
else if (c is not whitespace) 
      switch(op) to operate tmpNum (with poped number) 
      push result into numbers    
      update tmpNum = 0, op = c 
``` 
**method 3**: use two variables without stack         
use preResult, result, tmpNum to store result of last unit operation, updated result, tmp number                     
use op to store the **last operator** to operate current number                  
**trick**: **default sign is + for the first number**, **s.concat('x') to make the last operator is processed **            
```java
result = preResult = number = 0; op = '+'
iterate current char c after string concat("x")
    if (c is digit) get the tmpNum = tmpNum * 10 + c - '0'      
    else if (c is not whitespace)  
        switch op  
            +: result += number, preResult = number
            -: result -= number, preResult = -number
            *: result += -preResult + preResult * number, preResult *= number
            /: result += -preResult + preResult / number, preResult /= number
        number = 0
        op = c
```
**method 4** reduce update times  (only when op is + or -)                 
same as method 3, difference in switch                 
+ or -: result += preResult, preResult = + ? number : -number         
* : preResult *= number         
/ : preResult /= number          
return result + preResult          

**follow up**: add parentheses -> use two stacks num and op              
```java
iterate char in s          
    if meet ( push into op        
    else if meet ) while opStack.peek != (:
        pop 2 number and 1 operator, calculate and push the result into num , then op.pop() // (
    else if meet operator not ()
        while (op is not empty and operator has lower precedence than opStack.peek)
            //lower precedence: （ +- < */, +- < -, */ < /, / < *)
	    pop 2 number and 1 operator, calculate and push the result into num 
        op.push(operator)
    else meet a digit
        b = i, update i until s[i] is not a digit
        num.push(s.substring(b, i))
while op is not empty //finish calculating low precedence
    pop 2 number and 1 operator, calculate and push the result into num
return num.pop
``` 
 
<a name="s3" />   

## boundary problems       
### 84.  Largest Rectangle in Histogram   
_input_:  non-negative integer array, each is a histogram's bar height   
_output_: the area of largest rectangle in the histogram    
_essence_: find the boundary of the rectangle and update the maximum area        
**note**: when the current height is smaller than the peeked value, we need to update the value      
**method 1**: for every two boundaries, update the maximum common area O(n^3) time and O(1) space                 
two nested for loop to select two boundaries, another loop to find the minimum height            
**improve: find minHeight of the current pair using minHeight of the previous pair** O(n^2) time and O(1) space             
**trick**: inner loop is to find the right boundary given left boundary in outer loop, the height只会减少          
**method 2**: for each height find the longest range O(n^2) time and O(n) space          
use two array left/rightEndIndex to store the leftmost and rightmost index with height >= height[i]           
```java
leftEndIndex[0] = 0;                                         // rightEndIndex[len - 1] = len - 1; 
for (i = 1 to len - 1)                                       // for (i = len - 2 to 0) 
    curLeft = i - 1;                                         // curRight = i + 1
    while curLeft >= 0 and height[curLeft] >= height[i]      // while curRight < len and height[curRight] >= height[i]
        curLeft = leftEndIndex[curLeft] - 1;                 //     curRight = rightEndIndex[curRight] + 1;
    leftEndIndex[i] = curLeft + 1                            // rightEndIndex[i] = curRight - 1; 
```      
iterate each height, compute the area with this as minimum height and update maxArea                 
area = (rightEndIndex[i] - leftEndIndex[i] + 1) * heights[i]; maxArea = max(maxArea, area);
**method 3**: 遍历数组，每发现一个局部峰值，向前遍历所有的值，算出共同的矩形面积，每次对比保留最大值 O(n^2) time and O(1) space                          
iterate the array, when find a local maximum, iterate back all height, calculate common area and update maxArea，      
**method 4**: Divide and conquer O(nlogn)-O(n^2) time and O(n) space (Recursion with worst case depth n)             
The widest possible rectangle with height = minHeight. -> find minHeightIndex in [left, right] and get area                                                 
The maxArea confined to the left of the minHeight bar(subproblem)-> area(heights, left, minHeightIndex - 1)                          
The maxArea confined to the right of the minHeight bar(subproblem)-> area(heights, minHeightIndex + 1, right)                 
return Math.max(area, leftarea, rightarea)           
**improve**: use segment tree             
**method 5**: use a stack<index> to record the left end, curIndex as right end             
each element is pushed and popped once O(n) time and O(n) space                                         
**trick**: curIndex cur [0, len], if cur = len, curHeight = 0, else curHeight = heights[cur]           
i. if curHeight <= height[peek], right boundary r = cur, h = heights[peek]                   
iterate left while stack is not empty and curHeight <= height[peek]          
lastIndex = stack.pop, h = min(h, height[lastIndex]) = height[lastIndex]          
after pop,  l = stack is empty ? 0 : lastIndex = stack.peek() + 1           
area = h * (r - l)             
**trick**: the boundary is like substring(i, j), i is inclusive as begin, j is not inclusive as end + 1           
```java
stack of index
cur > stack.peek() -> offer
cur <= stack.peek() -> continuously poll,      
3  1  2  4  5  1
0  1  2  3  4  5                      index                 height
(0 - 0 + 1) * 3 = (1 - 0) * 3 -> [0, 1)                {*3}  1, 2, 4, 5, 1 
stack is empty (1 - 0) * 3  -> [0 ,1)                  {}, 1, 2, 4, 5, 1
~~~~~~~~~~~~~~~~~
{1}, 2, 4, 5, 1 -> {1, 2}, 4, 5, 1 -> {1, 2, 4}, 5, 1 -> {1, 2, 4, 5}, 1
~~~~~~~~~~~~~~~~~
(4 - 4 +1) * 5 = (5 - 4) * 5  -> 1, 2, 3, [4, 5)       {1, 2, 4, *5}, 1 
(4 - 3 +1) * 4 = (5 - 3) * 4  -> 1, 2, [3, 4, 5)       {1, 2, *4}, 1
(4 - 2 +1) * 2 = (5 - 2) * 2  -> 1, [2, 3, 4, 5)       {1, *2}, 1
(4 - 1 +1) * 1 = (5 - 1) * 1  -> [1, 2, 3, 4, 5)       {*1}, 1 //can omit
stack is empty after pop     
(4 - 0 +1) * 1 = (5 - 0) * 1  -> [0, 1, 2, 3, 4, 5)   {}, 
since 1 * (5 - 1) < 1 * (5 - 0), can omit this case, if stack is empty after pop, h is minimum height so far          
~~~~~~~~~~~~~~~~~  
{1} end                              
~~~~~~~~~~~~~~~~~
(5 - 0 + 1) * 1 = (6 - 0) * 1-> [0, 1, 2, 3, 4, 5, 6)                  {*1}      
```

### 42.  Trapping Rain Water   
_input_:  non-negative integer array, each is a brick with height and width of 1 
_output_: the area constrained by the bar that could trap water
_essence_: find the left and right boundary of a container    
**note**: when the current height is larger than the peeked value, we need to update the value        
**method 1**: for each position i in [1, len - 1], we get maxWallHeight = min(maxLeftHeight, maxRightHeight)           
each height contribute maxWallHeight - height[i], O(n^2) time and O(1) space                
**trick**: find maxLeftHeight in [0, i], maxRightHeight in [i, len - 1]            
**method 2**: improve using [Dynamic Programming](https://leetcode.com/articles/trapping-rain-water/#approach-2-dynamic-programming-accepted) O(n) time and O(n) space           
improve method 1 using multiple traverse + record to replace inner loop         
iterate from left to right, store the leftwallMaxHeight: lwallmax[0] = height[0]       
iterate from right to left, store the rightWallMaxHeight: rwallmax[len - 1] = height[len - 1]                      
iterate from left to right, totalwater += lowerWallHeight - height[i]        
**improve** use one array and two pass        
**method 3**: stack to record the left boundary index, curIndex as right boundary index          
```java
while i < len             // for (int i = 0; i < len; i++)
    while stack is not empty and height[i] > height[peek]            
        curHeight = height[stack.pop()] //if stack is not empty after pop, leftWall = height[peek], rightWall = height[i]       
        totalWater += stack.isEmpty() ? 0: (min(height[peek], height[i]) - curHeight) * (i - peek - 1)  //in for loop, add i--
    stack.offerFirst(i++)   // in for loop no i++    
```
**method 4**: use [two pointers](https://leetcode.com/articles/trapping-rain-water/#approach-4-using-2-pointers-accepted) to iterate the array in one pass O(n) time and O(1) space        
each time get smaller height index i (from left or left), and update the corresponding left/right index                           
update the curWallHeight if the smaller height (height[i]) > curWallHeight                                      
totalwater += curWallHeight - height[i] if curWallHeight > height[i]                     
