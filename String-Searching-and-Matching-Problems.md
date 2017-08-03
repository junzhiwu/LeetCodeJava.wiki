
## the position of each letter is the same       
**Assumption**: find substring of length m in string of length n          
**Brute-Force**: O(mn) time and O(1) space       
iterate the string, for each letter as a start of a string of m letters and check valid       
**Rabin-Karp**: map each m-length substring to an integer O(m + n) time and O(1) space                 
map each substring to a 10/26 radix number and use incremental computation during iteration              
get the hash values of target string and iterated substring       
if same further compare each letter of the two string          
remove the msb (leftmost) and add the new letter as the least significant digit (rightmost)           

```java
int RabinKarp(String s, String t, n, m) {
    int hashTarget = hash(t), hash = hash(s.substring(0, m);
    for (int i = 0; i < n - m; i++) {
        if (hash == hashTarget && s.substring(i, i + m).compareTo(t))  
            return i;
        hash = (hash % 10) * 10 + s.charAt(i + m) - '0'
    }
    return -1; //not found
}
```   
**KMP**:
**Boyer-Moore**:          

**substring problem**            
For most substring problem, we are given a string and need to find a substring of it which satisfy some restrictions. A general way is to use a hashmap assisted with two pointers.            
if the substring is of fix length, we can just iterate in one pass, otherwise we use a for loop        
```java
int findSubstring(string s){
        int[] map = new int[128];
        int remainCount = e.g. target.length(); // check whether the substring is valid (remainCount = 0)
        int left=0, right=0; //two pointers, one point to tail and one  head
        int len; //the length of substring

        for(char c: target) { /* initialize the hash map here */ }
        while(right<s.length()){
            if(map[s[right++]]-- ?){  /* modify counter here */ }
            while(/* counter condition */){  
                 /* update len here if finding minimum/maxmum*/
                //increase left to make it invalid/valid again
                if(map[s[left++]]++ ?){ /*modify remainCount here*/ }
            }  
            /* update len here if finding maximum*/
        }
        return len;
}
```
One thing needs to be mentioned is that when asked to find maximum substring, we should update maximum after the inner while loop to guarantee that the substring is valid. On the other hand, when asked to find minimum substring, we should update minimum inside the inner while loop.

76
438 
### 299. Bulls and Cows          
_input_: given two strings secret and guess         
_output_: return bullNum and cowNum in forsmat bullNum + "A" + cowNum + "B"       
bullNum: how many digits in guess string match secret number exactly in both digit and position (called "bulls")         cowNum: how many digits match the secret number but locate in the wrong position (called "cows").    
**assumption**: the secret "number" and guess string only contain digits, and their lengths are always equal.           
**fail method**: use map<digit, list of index>, two passes         
iterate secret digit, then iterate guess, if index of guess digit in map, list.remove(new Integer(index)         
if list is empty remove that entry         
fail on case 1234, 0111, **cowNum may over count for mismatch position cases **        
**trick**: bull check one time, cow maybe check more times            
**essence**: for matched case, bullCount will record the exact same times                   
**for unmatched cases, digit exist n times in secret, we can only minus n times (not affected by guess)**        
use hashMap => count[10] (only digits => 0 - 9)               
**method 1**: use two digitCount for secret and guess respectively + 2 passes               
iterate digit in secret and guess at the same pace, if matched bullCount++             
else update digit in coresponding count array       
iterate 10 digits in two count arrays, cowCount += min(secretDigitCount[i], guessDigitCount[i])           
**method 2**: use one digitCount array + 2 passes
iterate two string in 1st pass 
i. update mismatched number in secret digitCount[secret[digit]]++          
ii. update bullCount for matched case bullCount++          
iterate two string again to          
if two digits mismatch and count[guess[digit]] >0, cowCount++, digitCount[guess.charAt(i) - '0']--;          
**method 3**: one pass + one digitCount array                 
iterate guess and secret, update digitCount[digit] and cowCount if not match, else update bullCount       
```java
if two digit matches, bullCount++        
else 
    if count[secret[i]] >< 0, cowCount++        
    count[secret[i]]++, count[guess[i]]--            
```
### 28. Implement strStr()        
_input_: string haystack, string needle        
_output_: the index of the first occurrence of needle in haystack, or -1 if needle is not part of haystack. 
_essence_: find the first index of substring in haystack that equals needle       
_corner case_:if both strings are null, needle is empty or haystack.equals(needle) return 0              
**method 1**: check every substring of haystack that has needle's length       
O(n^2) time and space  haystack.substring(i, i + nlen).equals(needle)        
O(n^2) time and space: check each letter instead of comparing strings           
**method 2**: **Rabin-Karp**: O(n) time and O(1) space use BASE = 26, 
```
for (int i = 0 to nlen - 1)
   powerN = i > 0? powerN * BASE: 1;
   curHash = (curHash * BASE + haystack.charAt(i));
   needleHash = (needleHash * BASE + needle.charAt(i));     
for (int i = nlen to slen - 1)        
   if (nHash == hHash && hackstack.substring(i - nlen, i).equals(needle)) return i - nlen;
   curHash -= haystack.charAt(i - nlen) * powerN;
   curHash = curHash * BASE + haystack.charAt(i);
if (nHash == hHash && hackstack.substring(slen - nlen, i).equals(needle)) return slen - nlen;
```
## the position is not constrained         
### 383. Ransom Note         
_input_: an arbitrary ransom note string and another string containing letters from all the magazines         
_output_: return true if the ransom note can be constructed from the magazines; else false.        
_note_: Each letter in the magazine string can only be used once in your ransom note.          
**essence**: check if all letters in ransomNote has count <= that in magazine         
**method 1**: brute force, check for each character in letter whether the frequency is larger in magazine       
O(n^2) time and O(1) space, check all characters(not in letter) and multiple passes                    
**method 2**: use map<letter, count>         
first count all letters in magazine, then check ransomNote        
if map does not contain letter or the count is 0, return false         
reduce the count of letter in the map              
**method 3**: use int array count                  
first count all letters in magazine count[magazineLetter - 'a']++        
if count[ransomNoteLetter - 'a']-- = 0, return false         
   
### 520. Detect Capital          
_input_: Given a word, you need to judge whether the use of capitals in it is right or not.        
_note_: We define the usage of capitals in a word to be right when one of the following cases holds:                      
All letters in this word are capitals, like "USA".                    
All letters in this word are not capitals, like "leetcode".                    
Only the first letter in this word is capital if it has more than one letter, like "Google".                    
Otherwise, we define that this word doesn't use capitals in a right way.         
**assumption**: Note: The input will be a non-empty word consisting of uppercase and lowercase latin letters.                     
**trick**: (Character.isUpperCase/isLowerCase/char <= 'Z')          
**method 1**: use two int variables to count lowerLetter and upperLetter                  
invalid case i: if the count of lower letter > 0 and the current letter is upper case            
invalid case ii: if the count of upper letter > 1 and the current letter is lower case        
update lowerCount or upperCount            
**method 2**: just count upper letter (only low and upper case)                         
iterate the input string and count upper letter          
return count = 0 or count = len or (count = 1 and first letter is upper case)             
**method 3**: use definition          
valid case i: word.equals(word.toUpperCase())          
valid case ii: word.equals(word.toLowerCase())        
valid case iii: first letter is uppercase and the remaining substring is all lowercase         
Character.isUpperCase(word.charAt(0)) && word.substring(1).equals(word.substring(1).toLowerCase())         
**method 4**: combine two cases into one:             
valid case i: word.equals(word.toUpperCase())          
valid case ii: first letter is uppercase and the remaining substring is all lowercase         
Character.isUpperCase(word.charAt(0)) && word.substring(1).equals(word.substring(1).toLowerCase())         
**method 4**: regression expression match          
word.matches("[A-Z]+|[a-z]+|[A-Z][a-z]+")           

