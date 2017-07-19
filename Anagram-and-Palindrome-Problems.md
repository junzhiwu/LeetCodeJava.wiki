>  Example Questions Candidate Might Ask for string:
What about an empty string? Is it a valid palindrome?          

**trick**: 以每一个字符为中心，向两边寻找回文子串，(palindrome 和 water container 题目思路类似）

### 9 Palindrome Number         
_input_: an integer num         
_output_: whether the integer is a palindrome                  
_constraintes_: Do this without extra space.              
_corner case_: negative or 10's multiples -> false          
**thinking**:          
Could **negative** integers be palindromes? (ie, -1)            
If you are thinking of converting the integer to string, note the restriction of using extra space.           
You could also try reversing an integer. However, if you have solved the problem "Reverse Integer", you know that the reversed integer might **overflow**. How would you handle such case?          
**method 1**: get the MSB and LSB, reversely check digits at the two ends         
msbMask = pow(10, floor(log10(input)) or msbMask = 1, while (x / msbMask >= 10) msbMask *= 10;         
x %= msbMask, x /= 10, msbMask /= 100           
**method 2**: reverse the second half of the input, then check if 1stHalf = r2ndHalf or r2ndHalf / 10         
get the reverse of the second half until first half <= reversed second half
**method 3**: reverse the input and check if the reversed number is same as input O(n) time and O(1) space                     

### 125. Valid Palindrome
_input_:  a string          
_output_: if it is a palindrome,        
_constraint_: considering only alphanumeric characters and ignoring cases.         
_assumption_: an empty string is a valid palindrome.         
**method**: use two pointers, skip the nonalphanumeric char and compare two ends O(N) time and O(1)space         
isValid: Character.isLetterOrDigit(c) or (c >= 'a' && c <= 'z') || (c >= 'A' && c <='Z') || (c >= '0' && c <= '9')            
isSame: Character.toLowerCase(), compare two chars using ==         

### 5 Longest Palindromic Substring   
_input_: String s      
_output_: the longest palindromic substring in s     
_essence_: find the palindrome substring: resverse/two pointers/recursion    
**method 0**: get the reverse of s and longest common substring between s and s'      
find the longest common substring of two strings, **not working** if the longest common substring is not a palindrome        
**method 1**: brute force, O(n^3) time and O(1) space         
check every substring (two pointers as the start and end of substring) and update the maxLen           
from l = len to 1 to find if there is a substring of size l that is a palindrome (Rabin karp)                     
**method 2**: check length, O(n^2logn) time and O(1) space         
check substring of length from s.length to 0 is a palindrome              
binary search the length of the substring and use a sliding window to check palindrome      
**not working**: if the substring of the current length is not a palindrome, we do not know len+/-1 is, no 1/2 choice          
**method 3**: Expand Around Center, O(n^2) time and O(1) space   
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
**method 4**: dynamic programming O(n^2) time and O(n^2) space        
```
recursion formula:
dp[i, j] = true                                   if i == j
         = s[i] == s[j]                        if j = i + 1
         = s[i] == s[j] && dp[i + 1][j - 1]    if j > i + 1 
```
boolean[n][n] isPalindrome to record if boolean[start][end] is palindrome        
initially all false              
len = 1 isPalindrome[i][i] = true,      
len = 2 if exist i in [0, len - 2] that isPalindrome[i][i + 1] = true maxLen = 2                   
len >= 3
  
```
for (len = 3 to n)       
   for i = 0 to n - len        
       j = i + len - 1
       if isPalindrome(i - 1, j + 1) and s[i] = s[j]       
            if len > maxLen 
                 maxLen = len
                 start = i        
```
**method 5**: [Manacher’s Algorithm](http://www.geeksforgeeks.org/manachers-algorithm-linear-time-longest-palindromic-substring-part-1/) O(n) [time](https://www.quora.com/Where-can-I-find-the-easy-explanation-of-Manachers-algorithms-to-find-the-longest-palindrome-substring)               
```
1. add # and $ to string S to create a transformed string T like "$ l # l # l # ... # l #"      
在每一个字符的左右都加上一个特殊字符，比如加上'#, 由于第一个和最后一个字符都是#号，且也需要搜索回文，为了防止越界，我们还需要在首尾再加上非#号字符，实际操作时我们只需给开头加上个非#号字符，结尾不用加的原因是字符串的结尾标识为'\0'，等于默认加过了。           
tLen = SLen * 2 + 1, S[i] = T[i] / 2        
2. create a array P of tLen to store the radius of palindrome centered at T[i],       
P[i] = 1 + length of mirrored part, if palindrome is the letter itself, P[i] = 1 + 0 = 1          
i        0   1   2   3   4   5
S        1   2   2   1   2   2 
T      # 1 # 2 # 2 # 1 # 2 # 2 #
P      1 2 1 2 5 2 1 6 1 2 3 2 1
3. to update array P, we use two variables rMax and idx,          
idx is the center of the longest palindrome, the mirrored index i to idx is 2 * idx - i          
rMax is the rightmost letter of the longest palindrome          
use maxLen and maxStrCenter to get the length and center index of longest palindrome             
```
p[i] = rMax > i ? Math.min(p[2 * idx - i], rMax - i) : 1;            
**case 1**. if rMax > i, P[i] = min(p[2 * idx - i], rMax - i), [reference](http://www.cnblogs.com/grandyang/p/4475985.html)             
i. 当 rMax - i > P[j] 的时候，以S[j]为中心的回文子串包含在以S[idx]为中心的回文子串中，           
由于 i 和 j 对称，以S[i]为中心的回文子串必然包含在以S[idx]为中心的回文子串中，所以必有 P[i] = P[j]            
ii. 当 rMax - i <= P[j] 的时候，以S[j]为中心的回文子串不一定完全包含于以S[idx]为中心的回文子串中。           
基于对称性可知以S[i]为中心的回文子串向右至少会扩张到rMax的位置，即P[i] >= mx - i。rMax之后的部分是否对称需要继续匹配才知。          
**case 2**. rMax <= i 的情况，无法对 P[i]做更多的假设，只能set P[i] = 1，然后再去匹配了          
```
// update P[i] idx, rMax, rmaxLen and maxStrCenter
if (i + P[i] and i - P[i] is int boundary and S[i + P[i]] == S[i - P[i]]) P[i]++ 
if (rMax < i + p[i]) rMax = i + p[i]; idx = i;
if (maxLen < p[i]) maxLen = p[i]; maxStrCenter = i; //maxLen = mirrored part size + 1
int start = (maxStrCenter - maxLen) / 2;
return s.substring(start, start + maxLen - 1);
```
### 242 Valid Anagram    
_input_: two String s and t      
_output_: whether t is an anagram of s        
_assumption_: the string contains only lowercase alphabets.          
_essence_: check if the count of each character is same, or each character of sorted String is the same      
**method 1**: sort two string and check if the iteration is equal, O(nlogn) time and O(1) space             
**method 2**: count the number of each character, check if each char has same count     
> use HashMap O(n) time and O(n) space      
  use countTable (26) O(n) time and O(1) space          
_follow up_: What if the inputs contain unicode characters? How would you adapt your solution to such case?
use countTable[256] instead         

###  49. Group Anagrams
_input_: an array of strings, group anagrams together.       
_output_: the list of groups of anagrams                
_assumption_:  All inputs will be in lower-case.                 
_essence_: map the string of an anagram group to the same key                
**method 1**: brute force, two nested for loop O(kn^2) time and O(1) space                
for each string in the input, if it is not null, iterate the remain of the array
if met an anagram, add to the anagram list and set that string to null            
**method for checking anagram to each other**: use count[26], sort charArrays and check euqals            
**method 2**: use HashMap O(cn) time and O(n) space      
map<sortString, indexInResultList>              
map<hash<letter>multiplication, indexInResultList>, prime[26] stores the first 26 primes, which is hash(c - 'a')                   
map<letterCountToString, indexInResultList>, count each letter, append them as a string                     
```
new map<hash, index>(), new resultList
if (strs == null || strs.length == 0) return result;
for each not null string str
    key = hash(str) 
    if (!map.containsKey(key)) 
	result.add(new ArrayList<String>());
	map.put(key, result.size() - 1);
    result.get(map.get(key)).add(s);//result.size() - 1
return result;
```
**method 3**: map<sortString, anagramList>          
for each string, map<sortedString, anagramList>, then convert map.values() to List of ArrayList           
char[] to String: String.valueOf(ch) or new String(ch)       
list of values() to list of ArrayList, return ArrayList<List<String>>(map.values())         

### 246. Strobogrammatic Number           
_input_: a string of number       
_output_: check if the string is strobogrammatic         
_definition_: A strobogrammatic number looks the same when rotated 180 degrees (looked at upside down).         
**essence**: "69","018" are  strobogrammatic number         
**method**: two pointers, while (s <= e) if !isStrobogrammatic (str[s], str[e]) return false         
the check function(char a, char b) can be:       
use definition: if (a = b and a = 0, 1, 8) or (a = 6 and b = 9) or (a = 9 or b = 6) return true               
use hashmap: if !map.contains(a) or map.get(a) != map.get(b) return false (满足题意的数字不多)                  
use string contains: if "00 11 88 69 96".contains(a + "" + b) return true          
use string indexOf: if "00 11 88 69 96".indexOf(a + "" + b) >= 0 return true          

**method 2**: 
###  266. Palindrome Permutation                    
_input_:  a string                  
_output_: if a permutation of the string could form a palindrome.      
_essence_: check if the number of odd count character is 0 or 1      
**method 1**: brute force: count the oddCount letter                 
The given string could contain atmost all the ASCII characters from 0 to 127.         
Thus, we iterate over all the characters from 0 to 127.             
count each char in string, if count is odd, oddCount++, return oddCount <= 1          
**method 2**: use hashMap to count each char then iterate the k-v to check if <= 1 char has odd count         
**method 3**: use countMap[128] to replace hashMap, improve space in method 2 to O(1)     
**improve**: use one pass          
**method 4**: use HashSet to add and remove duplicate, check if the size <= 1 O(n) time and O(n) space              

### 267. Palindrome Permutation II         
_input_: Given a string s,          
_output_: return all the palindromic permutations (without duplicates) of it.        
Return an empty list if no palindromic permutation could be form.       
_hint_: If a palindromic permutation exists, we just need to generate the first half of the string.          
_hint_: To generate all distinct permutations of a (half of) string, use a similar approach from: Permutations II or Next Permutation.            
**essence**: palindrome size can be odd (odd count letter <= 1) and even           
use hashMap to count each letter, add the letter of odd count into String mid, if the mid's size > 1 return empty          
add each letter of half of its original size into another list (first half of the possible palindrome)         
**trick**: remove half the size of odd count letters will make 1 / 2 = 0. 3 / 2 = 1            
then permutation of the first half, add middle letter + reversed first half         
permutation refer to [permutationII](https://github.com/junzhiwu/LeetCodeJava/wiki/BackTracking-Problems#b2)        
**improve**: use countMap[256] instead of hashMap           
after get each letter's count, iterate countMap to find mid letter and half the size, add into len         
map[c] / = 2;  len += map[c];        
get permutation                       
```java
private void permute(int[] map, String mid, int len, List<String> result, StringBuilder tmpResult) {
    if (tmpResult.length() == len) {              
        result.add(tmpResult.toString() + mid + tmpResult.reverse().toString());            // StringBuilder reverse = new StringBuilder(s).reverse();      
        tmpResult.reverse(); //remember to reverse back                                     // result.add(s + mid + reverse);
        return;
    }
    for (int i = 0; i < 256; i++) { // backtracking just like permutation
        if (map[i] > 0) {
            map[i]--; tmpResult.append((char) i);                                           //tmpResult (String) is immutable, no need to add then remove 
            permute(map, mid, len, result, tmpResult);                                      //permute(map, mid, len, result, tmpResult + (char) i);
            map[i]++; tmpResult.deleteCharAt(tmpResult.length() - 1);
        } 
    }
}
```    


