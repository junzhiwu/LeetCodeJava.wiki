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