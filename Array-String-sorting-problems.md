### P442. Find All Duplicates in an Array    
_input_: two integer arrays     
_output_: the intersection array of input       
_essence_: record the unique numbers that appear in both input arrays    
**method 1**: sort two arrays, then use two pointers and hashes O(nlogn) time and O(n) space     
**method 2**: sort one array, then binary search the unique value of another array  O(nlogn) time and O(1) space       
**method 3**: use two HashSet, one is to get the unique number in one array, the other is to get the unique intersection, then created array and copy the resulting number in it and return  O(n) time and O(n) space   
**method 4**: use one hash set (attention for the duplicate in the longer array to avoid repeating) O(n) time and O(n) space

### P349 Intersection of Two Arrays
