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

**method 1**: improved:       
essence: we only need at most 2s1 to check     
check substring of s2 in (s1 + s1)            

### P5 Longest Palindromic Substring   
_input_: String s      
_output_: the longest palindromic substring in s     
_essence_: find the palindrome substring: resverse/two pointers/recursion    
**method 0**: get the reverse of s and longest common substring between s and s'      
find the longest common substring of two strings       
**method 1**: brute force, O(n^3) time and O(1) space         
check every substring (two pointers as the start and end of substring) and update the maxLen                   
**method 2**: binary search O(n^2logn) time and O(1) space (leetcode 3)  
binary search the length of the substring, and use a sliding window to check palindrome           
**method 3**: dynamic programming O(n^2) time and O(n^2) space
```
P(i,j) = true if S[i,j] is a palindrome       
         false otherwise    
P(i,j) = P(i + 1, j -1) and s[i] == s[j]  
P(i,i) = true 
P(i,i+1) = s[i] == s[i + 1]        
```
**method 4**: Expand Around Center, O(n^2) time and O(1) space   
```
private int start, maxLen;
longestPalindrome (s)
   if s.length < 2 return s
   for (int i = 0; i < len - 1; i++)
      checkPalindromeExtendFrom(s, i, i);  //assume odd length
      checkPalindromeExtendFrom(s, i, i + 1); //assume even length.
   return s.substring(start, start + maxLen)
checkPalindromeExtendFrom(s, l, r) 
   while (l > = 0 and r < s.length() and s[l] = s[r]) 
      l--, r++
   if maxLen < r - l - 1
      start = l + 1
      maxLen = r - l - 1    
```
**method 5[time](https://www.quora.com/Where-can-I-find-the-easy-explanation-of-Manachers-algorithms-to-find-the-longest-palindrome-substring)**: [Manacher’s Algorithm](http://www.geeksforgeeks.org/manachers-algorithm-linear-time-longest-palindromic-substring-part-1/) O(n) [time](https://www.quora.com/Where-can-I-find-the-easy-explanation-of-Manachers-algorithms-to-find-the-longest-palindrome-substring)               

### 242 Valid Anagram    
_input_: two String s and t      
_output_: whether t is an anagram of s      
_essence_: check if the count of each character is same, or each character of sorted String is the same      
**method 1**: sort two string and check if the iteration is equal, O(nlogn) time and O(1) space             
**method 2**: count the number of each character, check if each char has same count     
> use HashMap O(n) time and O(n) space      
  use countTable (26) O(n) time and O(1) space
