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
i If only nums2 cannot fit in memory, put all elements of nums1 into a HashMap, read chunks of the array that fit into the memory and record the intersections.   
ii If both nums1 and nums2 are so huge that neither fit into the memory, sort them individually (external sort),
 read (let's say) 2G of each into memory using the 2 pointer technique, then read 2G more from the array that has been exhausted. Repeat this until no more data to read from disk.external sorting: http://faculty.simpson.edu/lydia.sinapova/www/cmsc250/LN250_Weiss/L17-ExternalSortEX2.htm         
iii using Map-Reduce paradigm.          

### 252. Meeting Rooms       
_input_:  an array of array [si, ei] start and end time of meetings                  
_output_: wether a person can attend all meetings              
_corner case:_ null input or len <= 1 —> return true               
_assumption and constraint_: si <= ei         
_essence_: check whether any of two arrays are intersected          
**method 1**: check if all two array that ej > si or sj < ei, if not return false O(n^2) time and O(1) space                
**method 2**: sort the intervals array using start time, check each two consecutive intervals has intersection     
later interval.start < previous.end: O(nlogn)time and O(1) space       
**method 3**: sort the start and end time respectively, than iterate two array at the same time       
startTime[i] < endTime[i - 1] return false: O(nlogn) time and O(n) space        

### 75 sort colors     
_input_: an integer array with valus of three numbers 0, 1, 2      
_output_: the sorted input       
_assumptions_:  not suppose to use the library's sort function for this problem        
**method 1**: count and sort, use three arrays to store values of 1, 2, 3 than merge O(n) time and O(n) space        
**method 2**: use three-pointers to iterate the array and swap 0 and 2 in one pass O(n) time and O(1) space        
**method 3**: label the end index of three colors and update the next value       
when met num = 0: r:1, w:2, b:0   => nums[b++] = 2; nums[w++] = 1; nums[r++] = 0;
when met num = 1: r:1, w:2, b:1   => nums[b++] = 2; nums[w++] = 1;
when met num = 2: r:1, w:2, b:2   => b++ //nums[b++] = 2, nums[b] = 2 already        

### 280. Wiggle Sort     
_input_: an unsorted integer array       
_output_: sort input such that nums[0] <= nums[1] >= nums[2] <= nums[3]....       
_assumptions_: reorder it in-place         
**method 1**: sort the array then exchange odd indexed number with its consecutive next number O(nlogn) time             
**method 2**: iterate the array, if even indexed number is greater than previous number or odd indexed number is smaller than previous number, swap the current number with its previous number         
**method 3**: boolean expression: if (i & 1 == 0) == (nums[i] > nums[i - 1]) is true, swap the items       
_follow up_:sort input such that nums[0] < nums[1] > nums[2] < nums[3], i.e. no consecutive number is equal      
⏬
324. Wiggle Sort II        
_assumptions_: all input has valid answer.      
**distinct change**: avoid equal consecutive numbers  
**method 1**: sort the array, arrange numbers in min-max-min-max...        
WA: contra example: 1,1,2,2,3,3 => 1,3,1,3,2,2       
**method 2**: sort the array, arrange numbers from two halves(l1,l2...ln r1,r2,...rn) -> (l1, r1, l2,r2,...)        
WA: contra example: 1,2,2,3 => 1,2,2,3         
**method 3**: sort the array, arrange numbers from two halves(l1,l2...ln r1,r2,...rn) -> (ln, rn, ln-1, rn-1, ...)         
O(nlogn) time and O(1) space        
_follow up_: Can you do it in O(n) time and/or in-place with O(1) extra space?     
**improve**: we donnot need to sort the entire array, we just need to sort that left half < right half      
1 use **even** partition operation in quick sort: get kth largest element in an array       
2 get the median(s) and make them in the middle     
amortised O(n) time  and O(1) space      




