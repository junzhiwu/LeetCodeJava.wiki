### 5 Longest Palindromic Substring   
_input_: String s      
_output_: the longest palindromic substring in s     
_essence_: find the palindrome substring: resverse/two pointers/recursion      
**method 1**: brute force, O(n^2) time and O(1) space         
check every substring (two pointers as the start and end of substring) and update the maxLen                   
**method 2**: binary search O(nlogn) time and O(1) space (leetcode 3)  
binary search the length of substring, and use sliding window to check palindrome           
**method 3**:   
binary search the length of substring, and use sliding window to check palindrome        

### 242 Valid Anagram    
_input_: two String s and t      
_output_: whether t is an anagram of s      
_essence_: check if the count of each character is same, or each character of sorted String is the same      
**method 1**: sort two string and check if the iteration is equal, O(nlogn) time and O(1) space             
**method 2**: count the number of each character, check if each char has same count     
> use HashMap O(n) time and O(n) space      
  use countTable (26) O(n) time and O(1) space
