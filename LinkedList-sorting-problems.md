### 148. Sort List
_input_: a head node of a single linked list     
_output_: the head of the sorted input     
**method 1**: merge sort  O(nlogn) time and O(1) space   
dummy node + half the input (find the middle node of the linked list) + merge two sorted list        
**method 2**: quick sort + merge sort, O(nlogn)-O(n^2) time               
select a pivot, divide the list into 3 lists (<=> pivot), then merge(merge(sort(small), sort(equal)), sort(large))   
**method 3**: quick sort       
each time find a pivot, divide the list into 2 lists, smaller (<= > pivot), then merge(sort(begin, equalbegin), sort(equalTail, end))
### 147. Insertion Sort List