- [One Dimentional Array Sorting Problems](#h1)
- [Two Dimentional Array Sorting Problems](#h2)


<a name="h1" />        

## One Dimensional Array Sorting Problems        
### 561. Array Partition I        
_input_: an array of 2n integers           
_output_: sum of min(ai, bi) after group these integers into n pairs of integer, say (a1, b1), (a2, b2), ..., (an, bn) which makes sum of min(ai, bi) for all i from 1 to n as large as possible.        
_note_:       
n is a positive integer, which is in the range of [1, 10000].        
All the integers in the array will be in the range of [-10000, 10000].       
_essence_: make the smallest numbers as a group -> sort the array                
**method 1**: get all permutations[backtracking] of the input array and update the max sum of odd indexed numbers          
**method 2**: sort the array, then sum the numbers of odd index numbers                 
**method 3**: bucket sort: if we know the scope of the numbers in the array [-10000, 10000] in [20001]           
count the number in each bucket, iterate each bucket and sum all the odd sequence number (use odd ^= 1)       

### 581. Shortest Unsorted Continuous Subarray        
_input_: an integer array, 
_output_: the length of the shortest continuous subarray that if you only sort this subarray in ascending order, then the whole array will be sorted in ascending order, too.       
_assumptions_:            
Then the length of the input array is in the range [1, 10,000].        
The input array may contain duplicates, so ascending order here means <=        
**method 1**: brute force, for every number check if the following number is smaller, update the previous index as start (only first time), update the second index as end, O(n^2) time and O(1) space          
**method 2**: sort the array, check the leftmost and rightmost index with unmatched numbers as two ends       
O(N log N) time and O(n) space         
**method 3**: iterate the array in one pass (two directions) O(n) time and O(n) space              
from left to right: maintain the current max number, from right to left maintain the min number             
if the iterated ith number is < max, update the end index        
if 倒数第i个数nums[len - i - 1] > min, update the start index           

### 349 Intersection of Two Arrays    
_input_: two integer arrays     
_output_: the intersection array of input       
_essence_: record the unique numbers that appear in both input arrays    
**method 1**: sort two arrays, then use two pointers and hashes O(nlogn) time and O(n) space     
**method 2**: sort one array, then binary search the unique value of another array  O(nlogn) time and O(1) space       
**method 3**: use two HashSet, one is to get the unique number in one array, the other is to get the unique intersection, then created array and copy the resulting number in it and return  O(n) time and O(n) space   
**method 4**: use one hash set (attention for the duplicate in the longer array to avoid repeating) O(n) time and O(n) space

### 350 Intersection of Two Arrays II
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

###  360. Sort Transformed Array          
_input_: a sorted array of integers nums and integer values a, b and c.        
_output_: Apply a function of the form f(x) = ax2 + bx + c to each element x in the array, return the array in sorted order.          
_constraints_: Expected time complexity: O(n)          
**method 1**: apply function then sort the result array         
**method 2**: two pointers O(n) time + property of quadratic function curve           
if a > 0, parabolic is opening up, the mapped value at two ends are larger than that in the middle          
compare the mapped two ends, write the larger one to the right                 
if a = 0, linear function, compare the mapped value at two ends, write the large one to the right       
if a < 0, parabolic curve opens down, the mapped value at two ends are smaller than that in the middle       
compare the mapped two ends, write the smaller one to the left         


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

### 56 Merge Intervals         
_input_:  a collection of intervals,            
_output_: merge all overlapping intervals(start, end).             
**method 1**: (pq, list) sort the list of start, end in increasing order O(nlogn) time                   
add the first interval into the result as pre                        
iterate the sorted intervals, if the curIntervals.end <= pre.end, pre.end is updated as the max one                 
otherwise, add the current interval into result, add reset pre = cur                           
**method 2**: use two arrays to store start and end time, sort two arrays,        
iterate two arrays, if new start > last end, add into result, use two indices to iterate start and end array                   

### 57. Insert Interval        
_input_: a set of non-overlapping intervals,                
_output_: insert a new interval into the intervals (merge if necessary).          
_assumptions_: the intervals were initially sorted according to their start times.         
_essence_: check overlap of new interval and interval list,          
**method 1**: iterate the interval lists and merge           
```java
if newInterval is null or cur.end < newInteval.start // no overlap (cur is left to new)
    add cur interval to result        
elif cur.start > newInt.end // no overlap anymore (cur is right to new)        
  i. add newInt to result, newInt = curInt            
  ii. add newInt to result and newInt = null    
else these two intervals overlap, update the start (min start) and end (max end) for the merged interval   
```       
**method 2**: add intervals before new interval starts, update merged interval, add intervals after new intervals           
cur.end < newInterval.start, add cur to result list  (cur is left to newInterval)                    
cur.start <= newInterval.end, overlap, update min start and max end, then add to result list      
the remain intervals (cur.start > newInterval.end) are added to result list         
make the merged interval as new interval incase of overlapping with following intervals            

### [436. Find Right Interval](https://github.com/junzhiwu/LeetCodeJava/wiki/Searching-Problems)            

### 75 sort colors     
_input_: an integer array with valus of three numbers 0, 1, 2      
_output_: the sorted input       
_assumptions_:  not suppose to use the library's sort function for this problem        
**method 1**: count and sort, use three arrays to store values of 1, 2, 3 than merge O(n) time and O(n) space        
**method 2**: bucket sort: use 3 pointers to iterate the array and swap 0 and 2  O(n) time and O(1) space        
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
324. [Wiggle Sort II](https://discuss.leetcode.com/topic/71990/summary-of-the-various-solutions-to-wiggle-sort-for-your-reference) (quick select)             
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
step1. get the median and use three-way partitioning to partition the result into 3 parts, > = < medians        
step2. rearrange numbers > median into 1, 3, 5, 7... and rewrite numbers < median into 0, 2, 4, 6...,
> same as       
(1) elements smaller than the 'median' are put into the last even slots       
(2) elements larger than the 'median' are put into the first odd slots         
(3) the medians are put into the remaining slots.         
```
Index :       0    1    2    3    4    5    6    7    8  
Small half:   M        S(M)      S(M)      S(M)      S(M) 
Large half:       L(M)      L(M)      L(M)      L(M)
Index :       0    1    2    3    4    5    6    7    8     9
Small half:   M        S(M)      S(M)      S(M)      S(M)
Large half:       L(M)      L(M)      L(M)      L(M)      L(M）
index in partitioned array -> (1 + 2 * index) % (n | 1) 
n | 1 is the closest odd integer >= n
```
amortized O(n) time  and O(1) space      

### 215. Kth Largest Element in an Array (selection, heap, quick)     
_input_: an unsorted integer array       
_output_: get the kth largest number         
**method 1**: selection sort O(kn)time            
repeat k times: each time find the largest one in the remaining array of size len - i, swap it with the ith item             
**method 2**: sort the array and return the last but kth number O(n logn) time        
**method 3**: build maxHeap for the input array, extract max for k times        
**method 4**: use priority queue pq, put all numbers into pq, pop out len - k numbers and return the peeked one     
**method 5**: use partition in quick select until the size > pivot = k - 1, return the pivot        
select pivot improved: swap mid/random item with last before using the last item as pivot to make it random      

### 274/275. H-Index I/II (bucket sort)         
_input_: an unsorted integer array of citations                           
_output_: compute the researcher's h-index             
**definition**: h of all papers have >= h citations each, and the other N − h papers have < h citations each      
_corner case_ : if the input is null or empty return 0         
**essence**: sort the array in descending order, iterate the array from left to right              
if i >= citations[i] return i, after iterating all elements, return len          
**method 1**: sort the array in increasing order + iteration                           
```java
// i. iterate from right to left  h 篇 >= h                    // ii. iterate from left to right  N - h篇 <= h
for i = len - 1 to 0                                           for i = 0  to len - 1 
    if (len - i - 1 >= citations[i]) return len - i - 1;           if (citations[i] >= len - i return len - i
return len                                                     return 0
```
**method 2**:sort the array in increasing order + binary search            
```java
int len = citations.length, left = 0, right = len - 1;
while (left <= right) 
    int mid = left + (right - left) / 2;
    if (citations[mid] == len - mid) return len - mid      
    else if (citations[mid] > len - mid) right = mid - 1; // citations[mid] is too small 
    else left = mid + 1//citations[mid] is too large
return len - left
```    
**method 3**: bucket sort using hashmap/array O(n) time and O(n) space     
count papers for citation of 0 - len - 1 and citation >= len,    
accumulate paper with citation from high to low, if find accumulation# >= i return i       

### 164. Maximum Gap         
_input_ : a unsorted integer array 
_output_ : the maximum difference between the successive elements in its sorted form.
**method 1** use definition: sort the array and find the max consecutive absolute difference        
O(nlogn) time and O(1) space    
**method 2**: bucket sort         
find the max and min of the array, get the average bucket size: (max - min)/len - 1,        
new array bucketMin and bucketMax, iterate the numbers and update min and max for each bucket the number in      
iterate the range min-bucketMin[0],bucketMax[0]-bucketMin[1],...bucketMax[len - 2]-max, update the maxGap               
**method 3**: radix sort with radix of 2  O(n) time and O(n) space           
**method 4**: radix sort with radix of 10 O(n) time and O(n) space        
1 find the maximum value in nums array as the threshold to end while loop.
2 (nums[i] / powerOfTen) % 10 is used to get the digit, for each digit, its value serves as the index to
access the count array, which stores the index to access the numbers after sorting in sorted array.
3 calculate the maximum gap from the sorted array       
**method 5**: radix sort using treeMap to save list of numbers in a bucket (corresponds to a key value)        

### 179. Largest Number        
_input_ : a unsorted integer array 
_output_ :  the largest number formed by the numbers in the array        
essence: sort the array using the order of string form or each number (a, b) -> (a + b)         
corner case: all numbers are 0        
**method 1**: transfer all numbers into string format, sort them then append them as result, check corner case          
sort method             
1 sort String array using sort (array, new Comparator<String>(){public int compare(String a, String b)     
2 sort String array using sort (array, (a, b) -> (b + a).compareTo(a + b)) reverse order               
append method        
1 use stringBuilder to append all numbers and return sb.toString()      
2 use String.join("",array) instead of using stringBuilder          
corner case       
1 use stringBuilder/join: before appending or join check if the first number after sorting is 0, if so return "0"        
2 use stringBuilder + bigInteger transformation before toString: return new BigInteger(sb.toString()).toString();           
**method 2**: map + reduce                    
```
return IntStream.of(nums)
       .mapToObj(String::valueOf).sorted((a, b) -> (b + a).compareTo(a + b))
       .reduce((acc, str) ->  "0".equals(acc) ? "0" : acc + str).orElse("0");
```            

### 524. Longest Word in Dictionary through Deleting           
_input_:  a string and a string dictionary (list)                             
_output_: the longest string in the dictionary that can be formed by deleting some characters of the given string                  
_corner case:_ null input or null/empty dictionary, return input string or ""              
_assumption and constraint_:         
If there are more than one possible results, return the longest word with the smallest lexicographical order.          
If there is no possible result, return the empty string.          
_essence_:          
1 check string as the order of longest-> shortest, if of same length, in lexicographical order          
2 check if the input string can be formed, we cannot simply count the character, we need to keep the order          
we can iterate two strings, if a character in dictWord is matched, we just check the next word until all characters of dictWord are iterated (match), or all characters of input string are iterated (not match)                     
**method 1**: sort the dictionary then check whether the string can be formed in the input string         
O(nklogn) n is the length of dictionary and k is the size of word s        
use Collections.sort(d, new Comparator<String> {public int compare(String s1, String2) {}});          
use lambda expression: Collections.sort(d, (a,b) -> a.length() != b.length() ? -Integer.compare(a.length(), b.length()) :  a.compareTo(b)); (use compare is better than just minus to avoid overflow)               
**method 2**: no sort, check each word in dictionary, if it is candidate, then update if it's better             
just check each word in the dictionary, only update the word if it satisfies:           
1 all the characters of the dicWord are iterated and found in the same order in input String       
2 the new word has longer size:  the dicWord.length() > current longestWord.lenght()        
O(nk) n is the length of dictionary and k is the size of word s         
or the new word is smaller: dicWord.length() = current longestWord.lenght() and dicWord.compareTo(longestWord) < 0          
**method 3**: improve first check if the iterated dicWord is better, than check if it is a candidate               
isBetter: dicWord.length() < s.length() && dicWord.length() > longest.length() || dicWord.compareTo(longest) < 0        
isCandidate: all the characters of dicWord are in the s in the same order use indexOf() and startIndex     
```
startIndex = -1
for (char c: dicWord.toCharArray()) 
    startIndex = s.indexOf(c, start + 1)
    if (startIndex) < 0 return false
return true;
```

<a name="h2" />        

## Two Dimentional Array Sorting Problems              
###  296. Best Meeting Point        
_input_: a 2D grid of values 0 or 1, where each 1 marks the home of someone in the group.        
_output_: get minimal total travel distance to the meet point              
_assumption_: The distance is calculated using Manhattan Distance: dis(p1, p2) = |p2.x - p1.x| + |p2.y - p1.y|.         
essence: find the median position for both row and column dimension                
**method 1**: distance = sum (xpos - xmedian position) +  sum (ypos - ymedian position)            
record the rows with 1 and columns with 1 in two lists,          
find the median of the two lists (find kth largest + quick select) and calculate the total travel distance                   
**method 2**: no need to calculate the median position                  
distance = pos - medianpos => total Distance = rightPos - med + med - leftPos = rightPos - leftPos           
implemention1: O(mn) + O(nlogn) time to sort the list of col, O(min(m,n)) space       
record the rows with 1 and columns with 1 in row/col (one pass), return minDistance(row) + minDistance(col)          
implemention2: O(mn) time (no need to sort the list, use two pass to record both row and col in order)        
record the rows with 1 in rows, record the columns with 1 in col, return minDistance(row) + minDistance(col)                     
minDistance(list): sort the list,from the two ends calculate total += list[j--] - list[i++]          
**method 3**: from two ends, accumulate the distance to middle distance = sum (sum(left)) +  sum (sum(right))                  
bucket-sort: count the number of rows/columns in rowCount[n] and colCount[m]          
for both arrays, use two ends to accumluate the left/right distance for the smaller one        
```
i = 0, j = len - 1, left = count[i], right = count[j]
if left < right   total += left, left += count[++i]
else (right >= left) total += right, right += count[--j]       
```         
              

