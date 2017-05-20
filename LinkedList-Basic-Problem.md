### Remove, Reorder, Reverse     
### 138 Copy List with Random Pointer      
input: head node of a single random LinkedList     
output: new head of the deep copied LinkedList        
corner case: return null if the input is null      
**method1**: first pass copy all the nodes with next nodes O(n), second pass copy all the random nodes        
1 use hashMap to map the copied node to its index, then use the index to get the node O(n^2) time and O(n) space      
2 use hashMap to map copied to original node, avoid traversing index to find the copied node O(n)time and space            
**method2**: space complexity improvement      
3 iterate the original list two times, the first pass copy the next node, the second pass copy the random node         
4 use pointers instead of using hashMap: the original node's next node is its copy node in a single linked list.        
copy the random nodes:       
**if the random node is not null**: copyNode.random = node.next.random = node.random.copyNode = node.random.next       
then extract the original list and the copied list (use dummy node)        
* assumption: can change input, or after change then restore the input        
      
### 146 LRU Cache        
Design and implement a data structure for Least Recently Used (LRU) cache. It should support the following operations: get and put.          
get(key) - Get the value (will always be positive) of the key if the key exists in the cache, otherwise return -1.       
put(key, value) - Set or insert the value if the key is not already present. When the cache reached its capacity, it should invalidate the least recently used item before inserting a new item.       
**essence**: 
1 find the value given key: use **hash table<key, node>** to make the time of get() to be O(1)     
2 remove key-value pair: least recently used (use queue -> **LinkedList**)       
3 reorder key-value pair: move the got key-value to the tail of **LinkedList**      
The list of double linked nodes makes the nodes adding/removal/moving operations O(1).       
**method 1**: use double linked list and hash table     
```     
put(k,v): case 1 the key is already in the hash table: update the node's value and move the node to the tail          
          case 2 the key is new: 
              if the size = capacity:  remove the head node  
              add the new node to the tail       
get(k,v): use hash table to get the node
          move the node to the tail of linked list:
          1) remove the node 
          2) add the node to the tail of linked list
```
**method 2**: use LinkedHashMap(initialCapacity, loadFactor, accessOrder)        
In the constructor, set the [access order mode](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedHashMap.html#LinkedHashMap-int-float-boolean-): true for access-order, false for insertion-order         
[Override removeEldestEntry](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedHashMap.html#removeEldestEntry-java.util.Map.Entry-): automatically remove the least recent one when the size of map exceeds the capacity.
