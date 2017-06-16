Single Linked List Class    
size(): Returns the number of elements in the list    
isEmpty(): Return true if the list is empty and false otherwise     
first(): Return (but not remove) the first element in the list      
last(): Return (bu does not remove) the last element in the list      
addFirst(e): Adds a new element to the front of the list     
addLast(e): Adds a new element to the end of the list        
removeFirst(): Removes and return the first element of the list     

Double Linked List Class    
size(): Returns the number of elements in the list    
isEmpty(): Return true if the list is empty and false otherwise       
first(): Return (but not remove) the first element in the list     
last(): Return (bu does not remove) the last element in the list       
addFirst(e): Adds a new element to the front of the list     
addLast(e): Adds a new element to the end of the list      
removeFirst(): Removes and return the first element of the list        
removeLast(): Removes and returns the last element of the list

## [difference between poll and remove operations](http://stackoverflow.com/questions/32420943/what-is-the-difference-between-poll-pollfirst-polllast-removefirst-and-r)
> poll() : Returns the head of this list, or null if this list is empty    
remove() : Return the head of this list, throws NoSuchElementException if this list is empty    
pollFirst() is the same as poll().   
pollLast() return the last element of this list, or null if this list is empty    
removeFirst() is the same as remove()        
stack.push = deque.offerFirst()    
stack.pop = deque.pollFirst()      
addFirst vs offerFirst vs push vs add          

## java library        
### ArrayList        
boolean addAll(Collection<? extends E> c)         
Adds all of the elements in the specified collection to this collection (optional operation).        
e.g. arrlist.addAll(arrlist2);              
### LinkedList (not List, declare)          
    
