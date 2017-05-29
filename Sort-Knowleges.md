[sorting algorithms](https://courses.cs.washington.edu/courses/cse373/03au/lectures/sort2.pdf)       
Naive sorting takes O(n^2) time       
O(nlogn) time: heapsort, merge sort, and quicksort        
heapsort is in place but not stable (where entries which are equal appear in their original order)
merge sort is stable but not in-place (O(1) space)      
quicksort runs O(n^2) time in the worst case       
O(n) time: bucket sort, radix sort       
    
### radix sort [example](https://www.youtube.com/watch?v=YXFI4osELGU)           
applied: sort numbers       
_input_: integer array nums        
steps: i. find maximum and count the digits in radix of 10 as n, pad the remaining numbers with leading zeros (all N digits), after sorting we remove the leading zeros           
ii. sort numbers in n passes using the ith digit (i ∈ [1, n]) from right to left        
> new int[10] array as 10 buckets        
iterate the array and store each number into the bucket with index as the num % 10       
rewrite all the numbers from 0 - 9th buckets into nums     
             
   