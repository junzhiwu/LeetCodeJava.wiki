## Map        
### HashMap          

### LinkedHashMap          

### TreeMap is simply a Red-Black Tree(a kind of balanced Binary Search Tree                      
[TreeMap sort using its values](https://stackoverflow.com/questions/2864840/treemap-sort-by-value)                        
**Libraries in java**                
java.util.NavigableMap<Integer, Integer>         
**ceilingEntry(k)** Searching using ceilingEntry in TreeMap takes O(logn) time.                
returns the element of the TreeMap just with its key larger than the passed k        
returns null if no such element exists.        
**put(key, value)** Inserting an element into TreeMap takes O(logn) time.         
       

## [Set](http://www.programcreek.com/2013/03/hashset-vs-treeset-vs-linkedhashset/)       
### HashSet         

### LinkedHashSet      

### TreeSet      

### [BitSet](https://www.tutorialspoint.com/java/java_bitset_class.htm)                      
The BitSet class creates a special type of array that holds bit values. The BitSet array can increase in size as needed. This makes it similar to a vector of bits.          
**Constructor**:           
**BitSet**( ): This constructor creates a default object.         
**BitSet**(int size): This constructor allows you to specify its initial size, i.e., the number of bits that it can hold. All bits are initialized to zero.         
**[method](http://www.geeksforgeeks.org/bitset-class-java-set-1/)**      
int **cardinality**( ) Returns the number of set bits in the invoking object.
void **clear**() : zeros all bits, there is no bit in the bitset                
void **clear**(index): zero the bit specified by index         
void **clear**(startIndex, endIndex) zero the bits from startIndex to endIndex (not included)              
void **flip**(int index) reverse the bit specified by index         
void **flip**(startIndex, endIndex) flip the bits from startIndex to endIndex          
boolean **get**(int index) return the current state (boolean) of the bit at the specified index,        
_if the bit at index position is clear or > size: false, if index is negative throw exception _                
BitSet **get**(int startIndex, int endIndex) Returns a BitSet that consists of the bits from startIndex to endIndex. The invoking object is not changed.         
boolean **isEmpty**( )Returns true if all bits in the invoking object are zero.         
int **length**() Returns the size of the bit set (maxNumber + 1)       
int **nextClearBit**(int startIndex) Returns the index of the next cleared bit, (that is, the next zero bit), starting from the index specified by startIndex. if the bit at startIndex is not set, return that index                
int **nextSetBit**(int startIndex) Returns the index of the next set bit (that is, the next 1 bit), starting from the index specified by startIndex. If no bit is set, -1 is returned.      
void **set**(int index) Sets the bit specified by index       
void **set**(int index, boolean v) Sets the bit specified by index to the value passed in v. True sets the bit, false clears the bit.        
void **set**(int startIndex, int endIndex) Sets the bits from startIndex to endIndex.
void **set**(int startIndex, int endIndex, boolean v) Sets the bits from startIndex to endIndex, to the value passed in v. true sets the bits, false clears the bits.