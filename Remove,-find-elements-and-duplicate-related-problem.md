## problems to ask before solving it
Is the array sorted? 

## Find Problem ideas:      
1. reorder the array, then count and write, swap, use two pointers at two ends to "shrink" the array     
2. use hashTable or int[]count to record the count         
3. sort the array and binary search         
4. rewrite from right to left to avoid shifting      

169
268

### P442. Find All Duplicates in an Array    
_input_: array with 1 <= number <= size, all the elements appear once or twice    
_output_: the number that appears twice  
_essence_: record the count, use the restriction that all number <= size, use number - 1 as index    
**method 1**: use an additional hash table to store the count of number O(n) time and O(n) space    
**method 2**: iterate the array, and change the visited number indexed value  O(n) time and O(1) space     
we still need to get the original value back, the function should be reversible (negative operation then get absolute value, add size then mod)    
note the index is 0 based, we need to +/- 1 to get the value/index (before mod operation)   
**method 3**: rearrange the array to make arr[arr[i]-1] = arr[i] then record the number that doesn't match index O(n) time and O(1) space   
swap arr[i] with arr[arr[i]-1] until arr[arr[i]-1] = arr[i]    
if arr[i] = i + 1,  arr[arr[i]-1] = arr[i + 1 - 1] = arr[i] 

### P287. Find the Duplicate Number      
_input_: an integer array where each integer is between 1 and n (inclusive)  
_output_: at least one duplicate number must exist  
_assumption and constraints_: 
* you must not modify the array (assume the array is read-only) (cannot sort)
* use only constant, O(1) extra space and better than O(n^2) time
* there is only one duplicate number in the array, but it could be repeated more than once

**method 1**: brute force: O(n^2) time  
use two loops, outer loop fix nums[i], the other one iterate number in A[i + 1]..A[n]   
**method 2**: binary search O(nlogn) time (from 1 to nums.length - 1)    
each time choose the half with more numbers partitioned by the current middle number value.     
**method 3**: Floyd’s cycle-finding algorithm. O(n) time  https://en.wikipedia.org/wiki/Cycle_detection  
Use two indices slow and fast. If nums[slow] = nums[fast] they meet in a circle, the duplicate number must be the entry point of the circle when visiting the array from nums[0]. Then we just need to find the entry point.

### P41. First Missing Positive   
_input_: an unsorted integer array (may contain non positive number) 
_output_: the first missing positive integer
_assumption and constraints_: 
* use only constant, O(1) extra space and O(n) time
* the max number is nums.length + 1 (when all positive from 1 to nums.length)

**method 1**: brute force: use two loops, outer loop fix index i, the inner loop search i in array O(n^2) time  and O(1) space  
**method 2**: sort the array and binary search  O(nlogn) time and and O(1) space    
from 1 to nums.length，binary search the number if not found, return that number     
after loop, return max    
**method 3**: rearrange the array to make arr[arr[i]-1] = arr[i] then record the number that doesn't match index 
O(n) time and O(1) space    
swap arr[i] with arr[arr[i]-1] until arr[arr[i]-1] = arr[i]    
if arr[i] = i + 1,  arr[arr[i]-1] = arr[i + 1 - 1] = arr[i] 

## Remove Problem ideas:
count/record and overwrite       
swap from left to right or right to left      
depends on the input and requirement       
input: string or char array      
requirement: can change the input? order needs to remain? only care the satisfied or clear non-satisfied     

### 27. remove element          
_input_: int array          
_output_: new array length after the value removed         
_assumption:_ the order can be changed, constraint: remove in place with constant memory        
_subproblems:_ find element, remove the element: overwrite or swap it with non-targeted value          
**method 1**. iterate the array and overwrite the array (removing the target element and keep the order) O(n) time and O(1) space         
**method 2**. iterate the array and swap the value indexed by increasing index (result) with the "last non-target element" and shrink the range of array O(n) time and O(1) space        

### 283 move zeroes
input: int array, move the zeros to the end (no output)            
constraint:          
in-place without making a copy          
minimize the total number of operation           
maintaining the relative order of the non-zero elements.         
**method 0**. create another array, write the non-zero number of the original array into the new array           
O(n) time and O(n) space        
**method 1**. rewrite the non-zero numbers in order, then set the remaining position to 0         
O(n) time O(1) space           
improve:  A simple realization is for a non-0 number, the correct position can be its current position or an earlier position. to avoid writing zero in the second for loop        
All elements before the slow pointer (lastNonZeroFoundAt) are non-zeroes.       
All elements between the current and slow pointer are zeroes            
**method 2**. iterate the array, when we met a non-zero number, we swap it with the next ordered position.           O(n) time and O(1) space           
**method 3**. iterate the array, when met zero, reverse the array, then reverse the array again (without the zero), shrink the array ( left nonzero, right zero) O(kn) time and O(1) space               

### 26. Remove Duplicates from Sorted Array          
_input_: a sorted integer array  
_output_: the length of array after removing duplicates 
_corner case_: the array is null (return 0) or the length < 2 (return the length)
_subproblems_:
1 find duplicate，2 skip duplicate : check if duplicate (if not)          
3 overwrite when duplicate run has ended: change value at pre position 4 move pre “pointer"            
**method 1**. use two pointers (slow and faster) for iteration, one is in original array, one is for result：        
condition 1. 从第2 (i = 1, a=1)个数开始如果nums[i] > (!=) nums[i-1] 则 nums[a++] = nums[i]  return a            
condiiton 2. 从第2 (i = 1, a=0)个数开始如果nums[i] > (!=) nums[a] 则 nums[++a] = nums[i] return a+1           
**method 2**: use one index, the condition check just use the num iterated (same as (i = 1, a=0))           
for (int num: nums) if (nums[r] < num) nums[++r] = num           
Follow up what if duplicates are allowed at most twice?          

### P80. Remove Duplicates from Sorted Array II   
_input_: a sorted integer array         
_output_: the length of array after removing duplicates (duplicates are allowed at most twice)         
_corner case_: the array is null (return 0) or the length <= 2 (return the length)           
_subproblems_:        
record the count of each number and compare it with 2, or from k th number,
check the condition of rewrite: if num > nums[i-k]
**method 1**: use hashmap<number, count), if the counter is less than 2, rewrite the position            
O(n) time and O(m) space(m is the number of unique items) slow           
**method 2**: use an array to record the count of each number O(n) time and O(range) space          
**method 3**: use a variable count to record each number (using sorting condition) O(n) time and O(1) space        
if met duplicate (use index pre to store the last number): if count > k skip, else overwritenums[++pre] = nums[i]          
if met distinct number write to the array (nums[++pre] = nums[i]) and reset count = 1           
after finishing the loop, return pre + 1          
**method 4**: set condition on the max consecutive count: <= k consecutive number are equal: O(n) and O(1) time         
4.1，把个数融入一个判断条件i < k or nums[i] > nums[i - k]          
for (int num: nums) if (i < k or nums[i] > nums[i - k] ) nums[i++] = num;         
4.2 从第k个数开始iterate，如果当前数比第pre -k 个数要大就overwrite nums[pre]
int pre = k;             
for (int i = k; i < len; i++) if (pre < k or nums[i] >(≠) nums[pre-k]) nums[pre++] = nums[i];         
return pre    

### Remove vowels of string/char arrays      
_input_: string/charArray       
_output_: string     
**method 1**: record and place in two passes O(n) time and O(n) space       
record the non-vowels in a StringBuffer           
**method 2**: rewrite the char array and return subarray O(n) time and O(1) space 
iterate the char array, once found a vowel, swap with the next non-vowel char and return the sub array       
**method 3**: two pointers O(n) time and O(1) space      
use indices at two end to shrink the range of string, when met two vowels, exchange them    


### P219. Contains Duplicate II
_input_: int array and k      
_output_: boolean whether two number apart <= k and are equal     
_assumption and constraints_: the difference between i and j is at most k (no need and cannot sort)     
_corner case_:      
1)the array is null (false); 2)len <= k: same as contains duplicate; 3)len > k: check each k-group in the array     
**method 1**: brute force: compare every number of the array and the numbers k numbers away  O(kn) time and O(1) space    
**method 2**: use hashMap <number, index> O(n) time and O(n) space
check if the number has appeared before and if the index is k numbers away    
**method 3**: use hashSet to maintain a sliding window of size k O(n) time and O(n) space
if the index > k, remove the latest one nums[i - k - 1] then add new to check whether it is duplicate      

### P349. Intersection of Two Arrays
_input_: two int arrays      
_output_: the intersection (array) of these two arrays     
_questions_: are the arrays sorted? do we know the length or which is smaller     
_assumption and constraints_:1 Each element in the result must be unique. 2 The result can be in any order.  
_corner case_: one array is null, return an empty array            
**method 1**: sort two arrays, then use two pointers and hasheSets O(nlogn) time and O(n) space      
**method 2**: sort one array, then binary search the unique value of another array in the sorted array O(nlogn) time and O(1) space       
**method 3**: use two hashSets O(n) time and O(n) space      
one is to get the unique number in one array, the other is to get the unique intersection          
**method 4**: use one hashSet O(n) time and O(n) space      
_Trick_: attention the duplicate in the longer array: met a number in the set, add to result then remove in set        
 
### 350 Intersection of Two Array II
_input_:  two arrays         
_output_: the intersection of these two array        
_corner case:_  null input or len <= 1 —> return[]       
_assumption and constraint_:        
Each element in the result should appear as many times as it shows in both arrays.     
The result can be in any order.       
**method 1**: Merge Sort idea: sort two arrays, then use two pointers and list         
O(nlogn) time and O(1) space        
**method 2**: use one hash map count the number of each number and one list to store the intersection       
O(n) time and O(n) space      
> follow up         
1 What if the given array is already sorted? How would you optimize your algorithm? first one             
2 What if nums1's size is small compared to nums2's size? Which algorithm is better? second one       
3 What if elements of nums2 are stored on disk, and the memory is limited such that you cannot load all elements  
into the memory at once?          
i If only nums2 cannot fit in memory, put all elements of nums1 into a HashMap, read chunks of array that fit into the memory, and record the intersections.   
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
 