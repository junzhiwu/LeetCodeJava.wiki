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
### 6. ZigZag Conversion          
_input_: a string          
_output_: written in a zigzag pattern on a given number of rows         
**find the rule**:  
```      
r = 1 
0   1   2   3   4   5   6   7   8   9   A   B   C   D   E   F   G   H        
r = 2
0   2   4   6   8   A   C   E   G        
1   3   5   7   9   B   D   F   H         
r = 3
0       4       8       C       G
1   3   5   7   9   B   D   F   H 【3 = 4 - 1, 7 = 8 - 1】
2       6       A       E 
r = 4
0       6       C       
1   5   7   B   D   H   【5 = 6 - 1, B = C - 1】
2   4   8   A   E   G   【4 = 6 - 2, A = C - 2】
3       9       F
```
rule: first and last row, each number is apart a pattern size;         
minimum repeat pattern size: 2 * r - 2 if (r > 1)     
The pattern has two columns, for the second column there is missing element on the first and last row        
for each row i, if it's first or last row: i, 【i】 + patternSize, 【i + patternSize】 + patternSize, ...,       
else: i, i + 【patternSize - 2 * i】, 【i】 + patternSize, 【i】 + patternSize + 【patternSize - 2 * i】, ...            
```
if row# = 1 return s
pattersize = 2 * row# - 2   
for i = 0 up to row#    
   for j = i : patternSize : s.length() - 1
      result.add(s.charAt(j));
      if (i is not first or last row) 
         index = j + 