[sorting algorithms](https://courses.cs.washington.edu/courses/cse373/03au/lectures/sort2.pdf)       
Naive sorting takes O(n^2) time       
O(nlogn) time: heapsort, merge sort, and quicksort        
heapsort is in place but not stable (where entries which are equal appear in their original order)
merge sort is stable but not in-place (O(1) space)      
quicksort runs O(n^2) time in the worst case       
O(n) time: bucket sort, radix sort     
bucket sort:
the number of the buckets to use:   
This is a time-space tradeoff problem, more buckets you have better is time complexity, but more space needed.
    
### radix sort [example](https://www.youtube.com/watch?v=YXFI4osELGU)           
applied: sort numbers       
_input_: integer array nums        
steps: i. find maximum and count the digits in radix of 10 as n, pad the remaining numbers with leading zeros (all N digits), after sorting we remove the leading zeros           
ii. sort numbers in n passes using the ith digit (i ∈ [1, n]) from right to left        
> new int[10] array as 10 buckets        
iterate the array and store each number into the bucket with index as the num % 10       
rewrite all the numbers from 0 - 9th buckets into nums       
   
[Reference](https://betterexplained.com/articles/sorting-algorithms/#Radix_sort_BestAvgWorst_ON)

- [High-level thoughts](#h1)
- [Notes](#n2)
- [Bubble Sort [Best: O(n), Worst:O(N^2)]](#b3)
- [Selection Sort [Best/Worst: O(N^2)]](#s4)
- [Insertion Sort [Best: O(N), Worst:O(N^2)]](#i5)
- [Quicksort [Best: O(N lg N), Avg: O(N lg N), Worst:O(N^2)]](#q6)
- [Heapsort [Best/Avg/Worst: O(N lg N)]](#h7)
- [Counting sort [Best/Avg/Worst: O(N)]](#c8)
- [Bucket sort [Best/Avg/Worst: O(N)]](#b9)
- [Radix sort [Best/Avg/Worst: O(N)]](#r10)

<a name="h1" />       
    
### High-level thoughts       
* Some algorithms (selection, bubble, heapsort) work by moving elements to their final position, one at a time. We first sort an array of size N, put 1 item in place, then continue sorting the rest array of size N – 1 (heapsort is slightly different).        
* Some algorithms (insertion, quicksort, counting, radix) put items into a temporary position, close(r) to their final position. Then rescan the "sorted array", moving items closer to the final position after each iteration.
One technique is to start with a “sorted list” of one element, and merge unsorted items into it, one at a time.        
* Complexity and running time:      
  * Factors that will effect includes: algorithmic complexity, startup costs, additional space requirements, use of recursion (function calls are expensive and eat stack space), worst-case behavior, assumptions about input data, caching, and behavior on already-sorted or nearly sorted data                 
  * Worst-case behavior** is important for real-time systems that need to be guaranteed performance. For security, you want the guarantee that data from an attacker does not have the ability to overwhelm your machine.          
  * Caching** — algorithms with sequential comparisons take advantage of spatial locality and prefetching, which is good for caching.          
  * Algorithmic time vs. real time — The simple algorithms may be O(N^2), but have low overhead. They can be faster for sorting small data sets (< 10 items). One compromise is to use a different sorting method depending on the input size.             
  * “Comparison sorts” make no assumptions on the data and compare all elements against each other ( the majority of sorts). O(N log N) time is the ideal “worst-case” scenario (if that makes sense — O(N log N) is the smallest penalty you can hope for in the worst case). Heapsort has this behavior.
  * O(N) time is possible if we make assumptions about the data and don’t need to compare elements against each other (i.e., we know the data falls within a certain range or has some distribution). O(N) clearly is the minimum sorting time possible, since we must examine every element at least once (how can you sort an item you do not even examine?).     
  
<a name="n2" />      

### Notes         
* Assume we are sorting a list or array of N elements         
* Once sorted, smaller items are on the left (first item) and larger items are on the right (last item)        
 
<a name="b3" />       

### Bubble Sort [Best: O(n), Worst:O(N^2)]
Starting on the left, compare adjacent items and keep “bubbling” the larger one to the right (it’s in its final place). Bubble sort the remaining N -1 items.

* Though “simple” I found bubble sort nontrivial. In general, sorts where you iterate backwards (decreasing some index) were counter-intuitive for me. With bubble-sort, either you bubble items “forward” (left-to-right) and move the endpoint backward (decreasing), or bubble items “backward” (right-to-left) and increase the left endpoint. Either way, some index is decreasing.           
* You also need to keep track of the next-to-last endpoint, so you don’t swap with a non-existent item.         
 
<a name="s4" />  

### Selection Sort [Best/Worst: O(N^2)]           
Scan all items and find the smallest. Swap it into position as the first item. Repeat the selection sort on the remaining N-1 items.         
* I found this the most intuitive and easiest to implement — you always iterate forward (i from 0 to N-1), and swap with the smallest element (always i).        
 
<a name="i5" />  

### Insertion Sort [Best: O(N), Worst:O(N^2)]          
Start with a sorted list of 1 element on the left, and N-1 unsorted items on the right. Take the first unsorted item (element #2) and insert it into the sorted list, moving elements as necessary. We now have a sorted list of size 2, and N -2 unsorted elements. Repeat for all elements.

* Like bubble sort, I found this counter-intuitive because you step “backwards”           
* This is a little like bubble sort for moving items, except when you encounter an item smaller than you, you stop. If the data is reverse-sorted, each item must travel to the head of the list, and this becomes bubble-sort.          
* There are various ways to move the item leftwards — you can do a swap on each iteration, or copy each item over its neighbor         
 
<a name="q6" />  

### Quicksort [Best: O(N lg N), Avg: O(N lg N), Worst:O(N^2)]
There are may versions of Quicksort, which is one of the most popular sorting methods due to its speed (O(N lgN) average, but O(N^2) worst case). Here’s a few:

Using external memory:
* Pick a “pivot” item
* Partition the other items by adding them to a “less than pivot” sublist, or “greater than pivot” sublist
* The pivot goes between the two lists
* Repeat the quicksort on the sublists, until you get to a sublist of size 1 (which is sorted).
* Combine the lists — the entire list will be sorted
Using in-place memory:        
* Pick a pivot item and swap it with the last item. We want to partition the data as above, and need to get the pivot out of the way.      
* Scan the items from left-to-right, and swap items greater than the pivot with the last item (and decrement the “last” counter). This puts the “heavy” items at the end of the list, a little like bubble sort.
* Even if the item previously at the end is greater than the pivot, it will get swapped again on the next iteration.
* Continue scanning the items until the “last item” counter overlaps the item you are examining – it means everything past the “last item” counter is greater than the pivot.
* Finally, switch the pivot into its proper place. We know the “last item” counter has an item greater than the pivot, so we swap the pivot there.
* Phew! Now, run quicksort again on the left and right subset lists. We know the pivot is in its final place (all items to left are smaller; all items to right are larger) so we can ignore it.       

Using in-place memory w/two pointers:        
* Pick a pivot and swap it out of the way
* Going left-to-right, find an oddball item that is greater than the pivot
* Going right-to-left, find an oddball item that is less than the pivot
* Swap the items if found, and keep going until the pointers cross — re-insert the pivot
* Quicksort the left and right partitions
* Note: this algorithm gets confusing when you have to keep track of the pointers and where to swap in the pivot

Notes        
* If a bad pivot is chosen, you can imagine that the “less” subset is always empty. That means we are only creating a subset of one item smaller each time, which gives us O(N^2) behavior in the worst case.
* If you choose the first item, it may be the smallest item in a sorted list and give worst-case behavior. You can choose a random item, or median-of-three (front, middle, end).
* Quicksort is fast because it uses spatial locality — it walks neighboring elements, comparing them to the pivot value (which can be stored in a register). It makes very effective use of caching.
* The pivot is often swapped to the front, so it is out of the way during the pivoting. Afterwards, it is swapped into place (with a pivot item that is less than or equal to it, so the pivot is preserved).
* The quicksort algorithm is complicated, and you have to pass left and right boundary variables
 
<a name="h7" />  

### Heapsort [Best/Avg/Worst: O(N lg N)]        
Add all items into a heap. Pop the largest item from the heap and insert it at the end (final position). Repeat for all items.          
* Heapsort is just like selection sort, but with a better way to get the largest element. Instead of scanning all the items to find the max, it pulls it from a heap. Heaps have properties that allow heapsort to work in-place, without additional memory.
* Creating the heap is O(N lg N). Popping items is O(1), and fixing the heap after the pop is lgN. There are N pops, so there is another O(N lgN) factor, which is O(N lg N) overall.
* Heapsort has O(N lgN) behavior, even in the worst case, making it good for real-time applications        
 
<a name="c8" />  

### Counting sort [Best/Avg/Worst: O(N)]
Assuming the data are integers, in a range of 0-k. Create an array of size K to keep track of how many items appear (3 items with value 0, 4 items with value 1, etc). Given this count, you can tell the position of an item — all the 1’s must come after the 0’s, of which there are 3. Therefore, the 1’s start at item #4. Thus, we can scan the items and insert them into their proper position.         
* Creating the count array is O(N)
* Inserting items into their proper position is O(N)
* I oversimplified here — there is a summation of the counts, and a greatest-to-least ordering which keeps the sort stable.        
 
<a name="b9" />  

### Bucket sort [Best/Avg/Worst: O(N)]

<a name="r10" />  

### Radix sort [Best/Avg/Worst: O(N)] 
Get a series of numbers, and sort them one digit at a time (moving all the 1000’s ahead of the 2000’s, etc.). Repeat the sorting on each set of digits.           
* Radix sort uses counting sort for efficient O(N) sorting of the digits (k = 0…9)
* Actually, radix sort goes from least significant digit (1’s digit) to most significant, for reasons I’ll explain later (see CLRS book)
* Radix & counting sort are fast, but require structured data, external memory and do not have the caching benefits of quicksort. 

             
   