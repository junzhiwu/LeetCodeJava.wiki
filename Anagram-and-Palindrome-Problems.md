### 125. Valid Palindrome        
_input_: a String s       
_output_: if it is a palindrome        
_assumptions_: considering only alphanumeric characters and ignoring cases.        
_essence_: skip the non alphanumeric character (valid function) and check if valid char at two ends are the same           
**method 1**: create a reversed version and compare            
**method 2**: use two indices to traverse the string, one forwards, the other backwards.                            

### 266. Palindrome Permutation          
_input_: a String s       
_output_: if a permutation of the string could form a palindrome.      
_essence_: check if the count of all letters are even with at most one count is odd             
**method 1**: use HashSet to add and remove duplicate, check if the size <= 1, O(n) time and O(n) space             
**method 2**: count the number of each character, check if only <= 1 letter has odd count         
> use HashMap O(n) time and O(n) space       
use countTable (26) O(n) time and O(1) space                  

### 242 Valid Anagram    
_input_: two String s and t      
_output_: whether t is an anagram of s      
_essence_: check if the count of each character is same, or each character of sorted String is the same      
**method 1**: sort two string and check if the iteration is equal, O(nlogn) time and O(1) space             
**method 2**: count the number of each character, check if each char has same count     
> use HashMap O(n) time and O(n) space      
  use countTable (26) O(n) time and O(1) space        

### 567. Permutation in String         
_input_: two strings s1 and s2, 
_output_: return true if s2 contains the permutation of s1.      
_corner case_: if one is null or s1.length < s2.length => false          
_subproblem_: find substring in s1 that is a permutation of s2          
**method 1**: generate all permutations of the s2 and check if the permutation is a substring of s1.[backtracking]                 
O(n!) time: match all the permutations of s1 of length l1, with s2. n is the length of s1       
O(n^2) space: The depth of the recursion tree is n (the length of s1). Every node of the recursion tree contains a string of max length n.       
**method 2**: check if one of the substring x in s2 satisfies that sort(x).equals(sort(s1))         
O(l1logl1 + (l2 - l1)l1logl1) time and O(l1) space         
**method 3**: use a hashmap s1map to count the occurrence of all the characters in s1. use another hashmap s2map to count the occurrence of all the characters in each substring in s2 and check if the two hashmaps are identical           
O(l​1​​ + 26 ∗ l1​​ ∗ (l​2​​ − l1​​))) time and O(n) space      
**method 4**:  use a countMap to replace hashmap          
O(l​1​​ + 26 ∗ (l​2​​ − l1​​)) time and O(n) space       
**method 5**: get the s2's length l2, use slide window to check all substring of s1 with length of l2 if it's a permutation of s1         
iteration: O(n), check permutation: O(n) => O(n^2) time and O(1) space using countMap  or hashmap O(n) space         

### P5 Longest Palindromic Substring   
_input_: String s      
_output_: the longest palindromic substring in s     
_essence_: find the palindrome substring: resverse/two pointers/recursion    
**method 0**: get the reverse of s and longest common substring between s and s'      
find the longest common substring of two strings, not working if the longest common substring is not a palindrome        
**method 1**: brute force, O(n^3) time and O(1) space         
check every substring (two pointers as the start and end of substring) and update the maxLen 
**method 2**: check length, O(n^3) time and O(1) space         
check substring of length from s.length to 0 is a palindrome              
binary search the length of the substring and use a sliding window to check palindrome      
not working, since if substring of the current length is not palindrome, we do not know len+/-1 is, no 1/2 choice           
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
**method 5**: [Manacher’s Algorithm](http://www.geeksforgeeks.org/manachers-algorithm-linear-time-longest-palindromic-substring-part-1/) O(n) [time](https://www.quora.com/Where-can-I-find-the-easy-explanation-of-Manachers-algorithms-to-find-the-longest-palindrome-substring)           
