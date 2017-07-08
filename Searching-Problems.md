i. search for an element in an array (if duplicate appears, return a random one)           
l = 0, r = len - 1, m = (l + r) / 2 if nums[m] = e, return m, else if nums[m] < e l = m + 1, else r = m - 1        
ii. search for the first index of an element in an array            
l = 0, r = len - 1, if l = r check l, m = (l + r) / 2, if nums[m] >= e r = m, else l = m + 1                    
iii. search for the last index of an element in an array           
l = 0, r = len - 1, if l = r check l, m = (l + r + 1) / 2, if nums[m] <= e l = m, else r = m - 1         
or return iv(e + 1) - 1       
iv. search for the first index of an element > target in an array             
l = 0, r = len, if l = r return l, m = (l + r) / 2, if nums[m] <= e l = m + 1, else r = m                              

### 34. Search for a Range          
_input_: an array of integers sorted in ascending order,           
_output_: find the starting and ending position of a given target value.            
_assumption_: Your algorithm's runtime complexity must be in the order of O(log n).           
**method 1**: linear search iterate the array to find the two boundary index O(n) time         
**method 2**: binary search: find the first index and last index of the target        
first index:                   
last index: l = 0, r = len - 1, m = (l + r + 1) / 2 if nums[m] <= target, l = m + 1, else r = m
If the target is not found in the array, return [-1, -1].          
### 4. Median of Two Sorted Arrays    
_input_: two sorted arrays nums1 and nums2 of size m and n respectively.     
_output_: the median of the two sorted arrays      
_corner case_: if one array is null or empty return the median of the other array             
_constrains_:  the overall run time complexity should be O(log (m+n))        
**idea**: median definition and binary search kth number in 2 sorted arrays         
the median in an array: odd: middle number, even: average number of the two middle numbers        
**find Kth number in two sorted arrays using binary search**:          
if len1 < len2, swap array1 with array2,           
if shorter array (array2) is empty, find kth element in the longer array (array1)         
if k = 1, return the smaller one of array1[0] and array2[0]                                  
**method 1**: merge the two sorted array and get the median O(n+m) time and O(n + m) space         
**method 2**: not merge: binary search the median in two sorted arrays (recursion)         
if the total size is odd, return find the (size/2 + 1)th, else return average of (size /2)th and (size /2 + 1)th            
not consider odd/even: return (((size + 1) / 2)th + ((size + 2) / 2))th) / 2.0         
_trick_: ignore half part of A and B each step recursively by comparing the median of remaining A and B         
if (aMid < bMid) Keep [aRight + bLeft]       
else Keep [bRight + aLeft]  
**method 3**: O(log(min(M,N))) time         
O(n+m) time and O(n + m) space         

### 33 Search in Rotated Sorted Array           

### 436. Find Right Interval          
_input_: a set of intervals          
_output: the set of index of right intervals of each element in input          
**right interval**: for each of the interval i in input, if there exists an interval j whose start point is bigger than or equal to the end point of the interval i, we call that j is on the "right" of i.
**assumption and constraint**:            
For any interval i, you need to store the minimum interval j's index, which means that the interval j has the minimum start point to build the "right" relationship for interval i.          
If the interval j doesn't exist, store -1 for the interval i.          
Finally, you need output the stored value of each interval as an array.             
You may assume the interval's end point is always bigger than its start point.            
You may assume none of these intervals have the same start point.              
**method 1**: brute force, two nested for loops O(n^2) time and O(n) space          
for each interval, update a minStart (∞）to track the smallest index right interval          
if after iteration minStart is still ∞， set the right interval index -1          
**method 2**: Sort the intervals by start time, use map<Interval, index> to keep the original index          
linear search right interval: for ith interval, search interval **from i + 1 to len - 1**, once found break           
map + sort + search:  O(nlogn) + O(n^2) = O(n^2) time and O(n) space          
**method 3**: Sort the intervals by start time, use map<Interval, index> to keep the original index         
binary search right interval: for ith interval, search interval in [left, right] = **[i, len - 1]**                
```java
binaySearch(intervals, target, left, right) 
if left >= right return intervals[left].start >= target ? intervals[left] : null         
int mid = left + (right - left) / 2;
if (intervals[mid].start < target) return binaySearch(intervals, target, mid + 1, right) 
else return binaySearch(intervals, target, left, mid);
```
rightInterval[map.get(intervals[i])] = rightInterval == null ?  -1 : map.get(rightInterval);          
**method 4**: TreeMap<Interval.start, index>          
**trick**: use condition that no duplicate start, we can use it as key in treeMap                         
for each interval, use TreeMap.ceilingEntry(interval.end) to obtain the interval in the TreeMap with its Key (start) just larger than the end point of the currently chosen interval.         
```java
Map.Entry<Integer, Integer> rightIntervalStart = map.ceilingEntry(intervals[i].end);
rightInterval[map.get(intervals[i].start)] = rightIntervalStart == null ? -1 : rightIntervalStart.getValue();
```       
**method 5**: sort intervals by start and end respectively + hashMap + [iterating two sorted arrays](https://leetcode.com/articles/find-right-interval/#approach-5-using-two-arrays-without-binary-searchaccepted)             
sort input into two arrays by start time and end time respectively       
```java
for int i = 0 to end.len - 1
    while (j < start.len and start[j].start < end[i].end) j++       
    rightInterval[map.get(end[i])] = j == intervals.length ? -1 : map.get(start[j]);   
```   
