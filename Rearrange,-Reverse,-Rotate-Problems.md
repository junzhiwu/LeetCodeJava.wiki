### Questions to ask:
**What constitutes a word?**       
A sequence of non-space characters constitutes a word.     
**Could the input string contain leading or trailing spaces?**        
The reversed string should not contain leading or trailing spaces.      
**How about multiple spaces between two words?**       
Reduce them to a single space in the reversed string.      
### tricks:   
str.split(), str.trim(), str.substring()     
two pointers, reverse, cyclic replacements(189)           
> **check if a character is a vowel**:      
1 c == 'a' || c == 'A' || ...        
2 s = 'aeiouAEIOU' return s.indexOf(c) != -1      
- [One Dimentional Array Problems](#h1)
- [Two Dimentional Array Problems](#h2)


<a name="h1" />      

## One Dimensional Array Problems        
    
### 31. Next Permutation           
_input_:  an integer array                  
_output_: rearranges numbers into the lexicographically next greater permutation of numbers.            
_assumption and constraints_:          
If such arrangement is not possible, rearrange it as the lowest possible order (ie, sorted in ascending order).           
The replacement must be in place, do not allocate extra memory.          
_corner case_: if the array is null or length <= 1 return         
_essence_: increase the permutation as smallest as possible             
**method 1**:          
find k such that p[k] < p[k + 1] and entries after index k appear in decreasing order        
find the smallest p[l] such that p[l] > p[k] (l must exist since p[k] < p[k] + 1)         
swap p[k] with p[l]        
reverse the sequence after position k         
**method 2**:          
find last k such that p[k] > p[k - 1] and entries after index k - 1 appear in decreasing order        
reverse the sequence after position k - 1         
find the smallest p[l] such that p[l] > p[k - 1] (l must exist since p[k] < p[k] + 1)         
swap p[k - 1] with p[l]        

### 88 Merge Sorted Array       
_input_: two sorted integer arrays nums1 and nums2      
_output_: merge nums2 into nums1         
_assumptions and constraints_:            
nums1 has enough space ( the size that is greater or equal to m + n) to hold additional elements from nums2.        
The number of elements initialized in nums1 and nums2 is m and n respectively.       
**questions to ask**:       
i. where to store the merged array, if merged to one array, is the space large enough (>= m + n)         
ii. do we know the size of numbers in two arrays?         
**verify the variables**:       
i. what if two arrays or one array is empty         
**method 1**: use two pointers to iterate two arrays, if number in nums2 is smaller shift all numbers at >= ith position to right and write nums2[j] to ith position, else continue to next iteration         
worst case: all numbers in nums1 < nums2, (n + n - 1 + ... 1) = n^2, O(n^2 + m) time         
**method 2**: write from back, from n + m - 1 to 0 each time, we write the larger number and decrease the index of the array where the larger number is in until one array is already iterated         
if array1 is finished, we write all remaining numbers in nums2 back into nums1, else return (nums1 already there)         
O(m + n) time                
     
### 344 Reverse String     
_input_: string _output_: string      
_constraint and assumption_: solve it in-place in O(1) space         
_corner case_: if the string is null or empty return the same string      
**method 1**: brute force, O(n) time and O(n) space       
append the letters from the end to begin into the StringBuilder, convert it to a string           
**method 2**: two pointers, O(n) time and O(n) space        
shrink the string and swap the two ends until the middle        
**method 3**: recursion, O(n^2) time and O(n^2) space         
if the string has the length of 1, just return the string         
find the first half and second half substring, reverse them and combine them        


### 541 Reverse String II       
reverse the first k characters for every 2k characters counting from the start of the string.       
_input_: string _output_: string      
_constraint and assumption_:        
If there are less than k characters left, reverse all of them.    
If there are less than 2k but greater than or equal to k characters, then reverse the first k characters and left the other as original.       
The string consists of lower English letters only.        
Length of the given string and k will in the range [1, 10000]         
_corner case_: if the string is null or empty return the same string      
**method 1**: brute force, O(n) time and O(n) space     
convert the string into char array and itearte the array      
reverse i ~ min(len - 1, (i + k - 1))th chars, i += 2k             
               
### 345. reverse vowels of string
_input_: string       
_output_: string
_example_  hello : holle
_constraint and assumption_: The vowels does not include the letter "y".
_corner case_: if the string is null or empty return the same string
**method 1**: record and place in two passes O(n) time and O(n) space       
record the vowels in the first pass, in the second pass (reversely) overwrite the vowels 
**method 2**: record the position in two passes O(n) time and O(n) space    
record the position in index array, then reverse the vowel characters using index  
**method 3**: two pointers O(n) time and O(1) space      
use indices at two end to shrink the range of string, when met two vowels, exchange them 
**check vowels***:       
check if a char is a or A or e or E or i or I or u or U         
check if a "aeiouAEIOU".indexOf(char) != -1       

### 151 Reverse Words in a String     
"hello world" -> "world hello"        
_input_: string _output_: **string**, reverse the string word by word.      
_corner case_: if the string is null or empty return the same string      
**method 1**: use 2 StringBuilder and a stack, O(N) time and O(wW)space         
> iterate from left to right, if we meet a nonspace and not tab character, append it into a StringBuilder       else if the char is a punctuation, check if i = 0 or the previous char (s.charAt(i - 1)) is a punctuation, if not, we convert the word into a string and add to stack          
after storing all words, (do not forget to append to the last word, check if word.length()        
use a StringBuilder result to append the popped word from stack           

**method 2**: split the string using space and tab, iterate the array from end to begin, O(N) time and O(N) space       
str.split(“ “) = string array, each time check if string[i].equals(“”) or string[i].equals(“ “)      
**method 3**: iterate the string in reverse order, append the substring, O(N) time and O(1) space        
keep track of a word’s begin and end position, the result needs to add space after each word(not empty)     

### 186 Reverse Words in a String II      
"the sky is blue" -> "blue is sky the"     
_input_: **char array** _output_: void, reverse the string word by word in place                  
_constraint and assumption_:     
A word is defined as a sequence of non-space characters.      
The input string does not contain leading or trailing spaces and the words are always separated by a single space         
_corner case_: if the array is null or empty return      
**method 1**: two pointers and reverse, O(N) time and O(1) space         
reverse the whole array, then reverse each word         

### Check Rotation     
_input_: String s1 and s2      
_output_: whether s2 is a right rotation of s1      
_corner case:_  ask questions      
if one of the string is null, the other is not or two strings are of different length, return false       
both strings are empty or null return true                 
_essence_: find the substring of s1 + s1       
**method 1**: brute force O(n^2) time and O(n^2) space                 
each time rotate one char of string1 and check if these two string are equal,      
n strings to compare, each comparison of n chars, O(n^2) time and O(n^2) space      
**method 2**: check if s2 is a substring of s1 + s1  O(n^2) time and O(n^2) space                       
(s1+s1).indexOf(s2) != -1        
**method 3**. improved using two pointers O(2n) space O(n^2) time      
concatenate 2 string into 1 string, use two cursors to iterate 2 strings, then check if they are the same.       
n cases, in each case, compare n chars      
**method 4**. kmp algorithm     

### 189. Rotate Array         
_input_: int array and integer k _output_: void, rotate an array of n elements to the right by k steps.                  
_constraint and assumption_:     
_follow up_: in-place with O(1) extra space         
_corner case_: if the array is null or empty return     
[LeetCode Solution](https://leetcode.com/articles/rotate-array/#)       
**method 1**: brute force O(n*k) time and O(1) space        
shift the array by 1 step for k times           
**method 2**: Using Extra Array O(n) time and O(k % n) space     
every element at index i in the original array is placed at the index (i+k)   
1st pass: copy the last k numbers into the new array.          
2nd pass: shift the remaining n - k numbers right to the rotated position, then copy the stored k numbers      
**method 3**: Using Extra Array O(n) time and O(k % n) space          
copy nums[(i + k) % len] to another array, then copy back         
**method 4**: **Cyclic Replacements**  O(n) time and O(1) space          
**every element at index i in the** original array is placed at the index (i+k)       
1st pass: put the numbers in the new array. 
2nd pass: copy the new array to the original one.      
**method 5**: Reverse  O(n) time and O(1) space     
every element at index i in the original array is placed at the index (i+k)   
firstly reverse all the elements of the array       
reverse the first k elements and n - k elements       

### 557. Reverse Words in a String III   
"hello world" -> "olleh dlrow"     
_input_: **string** _output_: string, reverse the order of characters in each word within a sentence while still preserving whitespace and initial word order.              
_constraint and assumption_: In the string, each word is separated by single space and there will not be any extra space in the string           
**essence**: split and reverse             
**method 1**: two pointers and reverse, O(N) time and O(1) space         
find the two ends of a word and reverse that word in the char array from the input string                     
**method 2**: split the string and reverse each substring O(N) time and O(N) space        
split up the given string based on whitespaces       
reverse each individual string and concatenate the result.                

### 565. Array Nesting    
_input_: A zero-indexed array A consisting of N different integers is given.          
_output_: return the size of the largest set S[K] for this array.         
_constraints_:  The array contains all integers in the range [0, N - 1].        
Sets S[K] for 0 <= K < N are defined as follows:         
S[K] = { A[K], A[A[K]], A[A[A[K]]], ... }.         
Sets S[K] are finite for each K and should NOT contain duplicates.           
**method 1**: iterate each number in the array and count the loop starts from which         
O(n^2) time and O(1) space        
**method 2**: use set or boolean array to record visit state to avoid duplicate work and iterate every unique loop         
O(n) time and O(n) space        
**method 3**: change the value of visited number without using additional space  (make it negative, +/- length)             
O(n) time and O(1) space        
 

<a name="h2" />      
    
## Two Dimensional Array Problems          
### 48. Rotate Image      
_input_: an n x n 2D matrix representing an image.            
_output_: Rotate the image by 90 degrees (clockwise).          
**Follow up**: Could you do this in-place?          
**method 1**: reverse up side down then swap along diagonal         
**method 2**: transpose the matrix then flip each row horizontally        
**method 3**: swap one variables on four sides each time        
n / 2 layer, i -> n - i - 1
top <- left <- bottom <- right         

### 54. Spiral Matrix           
_input_:  a matrix of m x n elements (m rows, n columns),           
_output_: Return all elements of the matrix in spiral order.           
find the rule, find subproblems: repeat loop, find start node in four sides       
**trick**: not n * n, row size and column size may not equal          
iterate each layer [0 - min(m,n) / 2], each layer has m or n elements,             
we iterate each side with m - 1 or n - 1 elements          
**corner case**, if m = 1 or n = 1, add the remaining row/column            
**method 1**: recursion                  
**basecase**:  if m = 0 or n = 0 return           
if m = 1 add the last column and return;  if n = 1 add the last row and return            
**recursive call**: upper row (n - 1), right column (m - 1), bottom row (n - 1), left column (m - 1)                    
m -= 2, n -= 2, layer++         
**method 2**: iteration, for each layer = 0 to min(m, n) / 2            
add m elements in the upper row, n elements in the right column,         
check if m = 1 or n = 1, if so, we iterate the last side and break the for loop         
m elements in the bottom row, n elements in left column, m -= 2, n -= 2         
**method 3**: use a iteration to track the next element to process and the direction         
move right{0, 1} -> down{1, 0} -> left{0, -1} -> up{-1, 0}          

### 59. Spiral Matrix II            
_input_:  an integer n           
_output_: a square matrix filled with elements from 1 to n^2 in spiral order.          
**essence**: iterate the created array  n / 2 layers, each time we write n - 1 elements on four sides          
**method 1**: iteration, for each layer = 0 to min(m, n) / 2          
up row, right column, bottom row, left column           
**corner case**: if n is odd number, in the end we write matrix[layer][layer] = val++        
**method 2**: use a iteration to track the next element to process and the direction            
move right{0, 1} -> down{1, 0} -> left{0, -1} -> up{-1, 0},         
SHIFT[][] = {{0, 1}, {1, 0}, {0, - 1}, {-1, 0}, dir = (dir + 1) % 4;             

          







   


