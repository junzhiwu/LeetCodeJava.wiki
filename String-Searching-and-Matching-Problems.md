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
