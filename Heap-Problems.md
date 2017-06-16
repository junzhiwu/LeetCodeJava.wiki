### 23. Merge k Sorted Lists         
_input_: array of ListNode[lists], each element is a head node of a sorted singly linked list
_output_:  ListNode  newHeader of the merged linked list          
each time insert the head node of k lists into the minHeap if the list is null, skip                   
extract the min node, insert back min.next (not null) into a heap            
until the heap is empty      
```
PriorityQueue<ListNode> pq = new PriorityQueue<ListNode>(new Comparator<ListNode>(){
    public int compare(ListNode l1, ListNode l2) {
        return l1.val - l2.val;
    }
}
```
### 215. Kth Largest Element in an Array       

### 414. Third Maximum Number