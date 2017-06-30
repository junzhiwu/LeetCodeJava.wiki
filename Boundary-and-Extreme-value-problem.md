The extreme value is calculated within a range by two ends, use two pointers (when to move)   
search and check duplicate: use HashTable (additional space) to improve time complexity       
Useful method: HashMap, Two pointers, and Union find          

### 135 candy         
_input_: an integer array representing scores of children           
_output_: the minimum sum of candy you give according to the score          
_requirements_:            
Each child must have at least one candy.            
Children with a higher rating get more candies than their neighbors.            
_corner case_:  null input or len = 1 —> return 0            
**method 1**: O(kn) time ,k is the number of student that has less score the left child         
first pass: give each child one candy            
second pass (from left to right):           
if the child has score larger than both sides, give the max(l,r) + 1 to the child,          
else if only has more score than the first child, add one candy, else no candy            
third pass (from right to left):          
if the child has a score larger than both sides, give the max(l,r) + 1 to the child,          
else if only has more score than the first child, add one candy, else no candy            
get the max number of the two arrays, then add the sum to return            
**method 2**: 如果从左往右是递增的话，O(N) time 解决问题，问题出在递减的情况，从右往左扫就是递增了            
new array candy first pass: give each child one candy            
2nd pass (from left to right): if the child has score larger than left side, add one            
3rd pass (from right to left): if the child has score larger than right side, num = max(candy[i], candy[i+1]+1)                                                                  
get the sum of the candy array               
**method 3**: [observe local min/max and slope, count steps O(n) time and O(1) space](https://leetcode.com/articles/candy/#approach-2-using-two-arrays-accepted)            
```java
int count(int n)   
   return (n * (n + 1)) / 2;
    
int candy(int[] ratings) {
   if (ratings.length <= 1)  return ratings.length;
   int candies = 0, up = 0, down = 0, old_slope = 0;
   for (int i = 1; i < ratings.length; i++) {
       //check new change trending
       int new_slope = (ratings[i] > ratings[i - 1]) ? 1 : (ratings[i] < ratings[i - 1] ? -1 : 0);
       if ((old_slope > 0 && new_slope == 0) || (old_slope < 0 && new_slope >= 0)) {
           candies += count(up) + count(down) + Math.max(up, down); //update for new slop = 0 since the difference of up
           up = 0;
           down = 0;
       }
       if (new_slope > 0) up++;
       if (new_slope < 0) down++;
       if (new_slope == 0) candies++;
       old_slope = new_slope;
   }
   candies += count(up) + count(down) + Math.max(up, down) + 1;
   return candies;
}
```         

### 485. Max Consecutive Ones        


### 215. Kth Largest Element in an Array           
**method 1**: selection sort O(kn) time  and O(1) space                           
repeat k times to find the largest element in the remaining array of size n - i, swap it with nums[i]       
return nums[k - 1]        
**method 2**: sort return the last but kth element O(nlogn) time and O(1) space             
**method 3**: use minHeap(pq) O(nlogk) time       
iterate the array and add each number into the heap, if the heap.size > k, remove the min number       
**method 4**: quick select       
partition the array into two parts (>= pivot) and (< pivot)  
if the partition (> pivot) size = k, return pivot        
if size < k find (k -size) largest for the other partition        
else  find kth largest number in the left partition (size)         

### 414. Third Maximum Number       
_input_: an unsorted array.          
_output_: the third maximum number in this array. If it does not exist, return the maximum number.        
**assumption**: the third maximum here means the third maximum distinct number.         
**method 1**: first sort the array O(nlogn) time and O(1) space                    
if len < 3 return max
iterate from right to left and count the unique number, if count = 3 during iteration return         
after iteration return max       
**method 2**: use priority queue and hashset O(nlogi = n) time and O(1) space       
use minHeap(pq) of size 3 to store ith max numbers, if size > k, pq.remove         
if pq.size < 3 remove element until thre remains one element (largest) return pq.remove (poll)                      
**method 3**: use treeSet O(nlogk) time       
iterate the array and add each number to the treeset, if size > 3, treeset.remove(treeset.first())       
return treeset.size() == 3 ? treeset.first() : treeset.last()        
**method 4**: use 3 variales O(n) time and O(1) space        
```java
max1, max2, max3 (avoid infinity => null)      
iterate num in nums         
if num repeat continue, 
if max1 is null or met a number > num1  update max1 after store max1's original number to max2 after max3 = max2           
else (num < max1) if max2 is null or num > num2: update max2 = num after store max2's original number to max3          
else (num < max2) updae max3         
return max3 = null? max : max3       
```  
**trick**: check is null use ==, not equals           

###  628. Maximum Product of Three Numbers           
_input_: int array     
_output_: find the highest product you can get from three of the integers
_assumption_:           
The length of the given array will be in range [3,104]          
All elements are in the range [-1000, 1000].          
Multiplication of any three numbers in the input won't exceed the range of 32-bit signed integer.         
**method 1**. brute force  O(n^3) time      
select 3 from the array and get the product, then compare and get the maximum product:       
**method 2**. better solution sort the array O(nlogn) time        
return the larger one of nums[0]*nums[1]*nums[len-1] and nums[len-1]*nums[len-2]*nums[len-3]              
redundant work: no need to sort the middle number (no need to sort the whole array)
**method 3**. improved solution: O(n) time and O(1) space       
just maintain max1,max2,max3,min1,min2 5 variables              
**trick**: the max number or min number may have duplicates          
```java
max1, max2, max3 = -∞, min1, min2 = ∞
iterate num in nums         
    if max1 < num  update max1 = num after max3 = max2 and max2 = max1               
    else if max2 < num update max2 = num after store max2's original number to max3          
    else if max3 < num update max3 = num       
    if min1 > num  update min1 = num after min2 = min1               
    else if min2 > num update min2 = num
return Math.max(min1*min2*max1, max1*max2*max3)       
```
   
### 11. Container With Most Water    
_input_:  non-negative integer array, each is a point (i, ai) with vertical lines intersect with x-axis  
_output_: the max volume of container constrained by two end pointer and x-axis.     
_essence_: bucket principle, the volume depends on the shortest line            
**method 1**: brute force O(n^2) time and O(1) space     
use 2 loops, select 2 from n numbers, update the max area when it's larger than the recorded maximum    
**method 2**: two pointers O(n) time and O(1) space     
tricks: from two ends, each time drops and update the shorter line and update the max area when needed    
maxArea = max (maxArea, min(height[left], height[right]) * (right - left)            
**improve**: if the height keeps the same after moving one pointer, continue          
while (i < j && h == height[i]) ++i;
while (i < j && h == height[j]) --j;            

### 14. Longest Common Prefix              
_input_:  an array of strings            
_output_:  the longest common prefix string              
**method 1**: horizontal scanning O(n*k) time O(1) space          
n is the array length, k is the average length of the string               
use 2 loops, for each string update the current longest common prefix                         
**method 2**: vertical scanning: Imagine a very short string is at the end of the array.           
check each letter in the first string, iterate other strings if found no matching or smaller length update          
**method 3**: iterate consecutive two string, check the letter with first string                       
**method 4**: sort the array, get the common prefix of the first and last string              
**method 5**: binary search the length of the common prefix from [1, strings[0].length]           
each time check if the prefix of length in each string is the same        
**method 6**: divide and conquer longestCommonPrefix(input, begin: 0, end: len - 1)                  
if begin = end return ""        
if begin = end - 1 return input[begin]        
prefix1 = findCommonPrefix(input, begin, mid), prfix2 = findCommonPrefix(input, mid, end)       
find the max consecutive common letters of prefix1 and prefix2 as len           
return prefix1.substring(0, len)          

### 243. Shortest Word Distance          
_input_:  a list of words and two words word1 and word2       
_output_: return the shortest distance between these two words in the list.               
_assumption_: You may assume that word1 does not equal to word2, and word1 and word2 are both in the list.            
**method 1**: stores the positions in two arrayList, use two nested for loops to find min distance       
O(n ^ 2) time and O(n) space        
**method 2**: each time update the index if found a new matched element, then update the minDifference        
index1 = index2 = -1, if words[i].equals(word1) index1 = i, else if words[i].equals(word2) index2 = i        
if abs(index2 - index1) is smaller, we update it as the minDifference         
**method 3**: use one variable index (default -1), since each time we can update at most one element            
```java
for (int i = 0; i < words.length; i++) 
    if (words[i].equals(word1) || words[i].equals(word2))
        if (index != -1 && !words[i].equas(words[index]) 
            update minDifference if it > abs(index - i)
        index = i       
```

### 228. Summary Ranges           
_input_: a sorted integer array without duplicates           
_output_: the summary of its ranges.      
_example_: [0,1,2,4,5,7], return ["0->2","4->5","7"].          
    


### 209. Minimum Size Subarray Sum    
_input_:  an array of n positive integers and a positive integer target
_output_: the minimal length of a contiguous subarray of which the sum ≥ s   
_corner case_: if there isn't one, return 0 instead     
**method 1**: brute force: O(n^2) time and O(1) space     
for each number num, get the smallest number of continuous numbers started from that number with sum >= target    
update the min length if it is larger than the current length     
to get the smallest length: continuously add the iterated number until the sum >= target     
sum is calculated from scratch each time: **repeated work** => we can use the result from the previous operation      
**method 2**: sliding window using two pointer O(n) time and O(1) space       
use two pointers to represent the start and end index of the subarray,     
if the current sum < target, move end right to increase the length   
once the sum >= target, repeatedly move start right to decrease the length until the sum < target, during which update the minLen if it is larger than the decreased length        
**method 3**: binary search the length O(nlogn) time and O(1) space       
if the subarray of midLen has sum >= target, endLen = midLen - 1, update minLen        
else beginLen = midLen + 1

### 3. longest substring without repeating characters 
_input_:  string     
_output_: the length of the longest substring without repeating characters.     
_corner case_: string is null or empty return 0            
**method 1**: brute force: O(n^2) time and O(1) space     
for each number char as head, get the length of the longest non-repeating substring     
update the max length if it is larger than the current length     
each iteration, move only head or tail   
**another brute force method:**
for each number char as the tail (from right to left), get the length of the longest non-repeating substring        
the start index is updated as the last duplicate index       
case 1: all the chars before the tail is unique, the length is i + 1       
case 2: there is a duplicate (at index i) char before the tail, the maximum length of unique character is tail - i          
**method 2**: HashSet and sliding window O(n) time and O(k) space      
HashSet is used to check duplicate, (can also use charMap, an integer array that stores the character count)
sliding window:    
1 use queue to store the current substring of unique characters O(n) space    
2 use two pointers to represent the start and end index of the substring O(1) space      
**method 3**: binary search the length O(nlogn) time and O(1) space   
length is reduced by the scale of 2, checking substring of length costs O(n) time      
**method 4**: improve method 2: map the character to its index. keep the start index of unique char-substring                       
We can skip the characters immediately when we found a repeated character: if s[j] have a duplicate in the range[i,j) with index j', we don't need to increase i little by little. We can skip all the elements in the range [i, j'] and let i be j' + 1 directly     
```
for i = 0, j = 0, j < n, j++
if map.containsKey(s.charAt(j))                  //left = max(left, m[s[i]]);            
    i = Math.max(map.get(s.charAt(j)), i)        
update maxLen if j - i + 1 > maxLen              //maxLen = max(maxLen, i - left);
map.put(s.charAt(j), j + 1)                      //map[s.charAt(i)] = i;
```
use constant space int[128] to improve the space complexity of HashMap     

### 76. Minimum Window SubString    
_input_:  String s and String t
_output_: minimum substring of s that contains all the characters of t    
_subproblem_: find the substring that contains all the characters and get the smallest length     
we can use a counter to track how many characters are contained, and which char is covered or not            
**method 1**: use two pointers O(n^2) time and O(n) space     
use two pointers as the begin and end of subString **_tmp_**, each time move one pointer to add (reduce) one char     
use hashMap to track the count change of each char in **_tmp_**, when met matched char after moving start (end) right, decrease (increase) the count
use _totalCount_ to track whether all the characters in String t is covered in the **_tmp_**          
trick: to avoid overmatch, update totalCount only when count for a char in String t is a positive    
**method 2**: use int array **_charMap_** instead of hashMap O(n) time and O(1) space     

### P128. Longest Consecutive Sequence    
_input_:  an unsorted array of integers  
_output_: the length of the longest consecutive elements sequence.     
_constraints_: and assumption: run in O(n) complexity, no need to remain the order          
_corner case_:  null input or len <= 1 —> return (do nothing)             
**method 1**: sort the array and find the length of longest consecutive integers O(nlogn) time       
trick: duplicate      
**method 2**: HashSet or HashMap<num, num + 1> O(n) time and O(n) space     
in the first pass: add all the unique number into the HashTable        
in the second pass: if number + 1 is in the array, we increase the length by 1     
trick: avoid repeated work: record the path of visiting number (additional space)       
improvement: check the start number, if number - 1 is not in the hashSet, number is the start point    
then we count the consecutive number from start number, and update the maxLen      
trick: use hashmap, iterate entry<K,V> and use mapped value(V) to get the next consecutive number, which is simplified using HashSet: just iterate the num array      
**method 3**: Union Find O(n) time and O(n) space     
union find set: deal with the merge and search for isolated sets, put the elements of same category into one set. 
essence: put the consecutive number into one group, then get the maxLen from the groups
trick: assign the max consecutive length to two end of the consecutive list and the current number
1 get length of numbers contains num -1 (c1) and length of numbers contains num + 1(c2)   
2 update the current consecutive length: c = c1 + c2 + 1    
3 map the num, num - c1, num + c2 to c




