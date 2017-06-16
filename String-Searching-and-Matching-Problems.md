**Assumption**: find substring of length m in string of length n          
**Brute-Force**: O(mn) time and O(1) space       
iterate the string, for each letter as a start of a string of m letters and check valid       
**Rabin-Karp**: map each m-length substring to an integer O(m + n) time and O(1) space                 
map each substring to a 10/26 radix number and use incremental computation during iteration              
get the hash values of target string and iterated substring, if same further compare each letter of the two string          
remove the most significant digit (leftmost) and add the new letter as the least significant digit (rightmost)         
