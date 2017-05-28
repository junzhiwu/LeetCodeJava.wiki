### P349 Intersection of Two Arrays    
_input_: two integer arrays     
_output_: the intersection array of input       
_essence_: record the unique numbers that appear in both input arrays    
**method 1**: sort two arrays, then use two pointers and hashes O(nlogn) time and O(n) space     
**method 2**: sort one array, then binary search the unique value of another array  O(nlogn) time and O(1) space       
**method 3**: use two HashSet, one is to get the unique number in one array, the other is to get the unique intersection, then created array and copy the resulting number in it and return  O(n) time and O(n) space   
**method 4**: use one hash set (attention for the duplicate in the longer array to avoid repeating) O(n) time and O(n) space

### P350 Intersection of Two Arrays II
_input_: two integer arrays     
_output_: the intersection array of input   
_assumption and constraints_:     
Each element in the result should appear as many times as it shows in both arrays.      
The result can be in any order.      
_essence_: record the count of numbers that appear in both input arrays    
**method 1**: sort two arrays, then use two pointers and a LinkedList/array to record the intersection O(nlogn) time and O(n) space     
**method 2**: use one HashMap to count the unique number in the shorter array, and a list to get the intersection, then created array and copy the resulting number in it and return  O(n) time and O(n) space   
**follow up**   
> What if the given array is already sorted? How would you optimize your algorithm?  1st method            
What if nums1's size is small compared to nums2's size? Which algorithm is better?   2nd method         
What if elements of nums2 are stored on disk, and the memory is limited such that you cannot load all elements into the memory at once?      
If only nums2 cannot fit in memory, put all elements of nums1 into a HashMap, read chunks of the array that fit into the memory and record the intersections.
If both nums1 and nums2 are so huge that neither fit into the memory, sort them individually (external sort), then read 2 elements from each array at a time in memory, record intersections.