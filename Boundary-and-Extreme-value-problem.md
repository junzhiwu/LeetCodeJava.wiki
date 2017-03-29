### P11. Container With Most Water    
_input_:  non-negative integer array, each is a point (i, ai) with vertical lines intersect with x-axis  
_output_: the max volume of container constrained by two end pointer and x-axis.     
_essence_: bucket principle, the volume depends on the shortest line            
**method 1**: brute force O(n^2) time and O(1) space     
use 2 loops, select 2 from n numbers, update the max area when it's larger than the recorded maximum    
**method 2**: two pointers O(n) time and O(1) space     
tricks: from two ends, each time drops and update the shorter line and update the max area when needed    
maxArea = max (maxArea, min(height[left], height[right]) * (right - left)


### P76. Minimum Window SubString    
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






