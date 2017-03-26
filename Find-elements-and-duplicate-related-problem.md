## problems to ask before solve it
Is the array sorted? 

## **Find or remove (duplicate) elements**
### ideas:
1. reorder the array, then count and write, swap, use two pointers at two ends to "shrink" the array 

**P442. Find All Duplicates in an Array**    
_input_: array with 1 <= number <= size, all the elements appear once or twice    
_output_: the number that appears twice  
_essence_: record the count, use the restriction that all number <= size, use number - 1 as index    
**method 1**: use an additional hash table to store the count of number O(n) time and O(n) space    
**method 2**: iterate the array, and change the visited number indexed value  O(n) time and O(1) space
* we still need to get the original value back, the function should be reversible (negative operation, add size)
* note the index is 0 based, we need to +/- 1 to get the value/index