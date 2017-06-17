# Basic Comparisons

- [Data Structure and ADT](#dt)
- [LinkedList vs ArrayList](#list)
- [HashMap vs. TreeMap vs. HashTable vs. LinkedHashMap](#map)
- [Set vs. List vs. Map](#setlistmap)
- [BST vs. HashTable](#search)
- [BFS vs. DFS](#graph)
- [Graph vs. Tree](#treegraph)
- [Time Analysis](#TimeSpaceAnalysis)

<a name="TimeSpaceAnalysis" />

# Time analysis          
**Asymptotic runtime**: use big O, big Θ (theta), and big Ω (omega) to describe how the runtimes scales (rate of increase)       
big O describes an upper bound on the time, the algorithm is at least as fast as (<=)     
big Ω describes an lower bound on the time, the algorithm won't be faster than (>=)    
big Θ means both O and Ω, Θ gives a tight bound on runtime (we always try to offer the tightest description)      
note: drop the constant and the non-dominant terms, but for the expression with different input a and b, keep both      

describe runtime in three different ways: Best/Worst/Expected Case      

the relationship of Best/Worst/Expected case and O/Ω/Θ: NO particular relationship       
Best, worst and expected cases describe the time for particular inputs or scenarios       
Big O, Ω and Θ describe the upper, lower, and tight bounds for the runtime       

**calculate runtime:**           
**1 recursive pattern**:       
when you have a recursive function that makes multiple calls, the runtime will often (but not always) look like O(branches^depth), where branches is the number of times each recursive call branches.        
**trick**: the base of log doesn't matter for big O since logs of different bases are only different by a constant factor,  the base of exponent does matter, they are different by a factor of 2^n        
**2 log n run time**:         
when you see a problem where the number of elements in the problem space get halved each time, that will likely be O(log n) time. With each comparison, we go either left or right. Half the nodes are on each side, so we cut the problem space in half each time.           
**3 what the code does**: e.g. iterate through the array twice       
**4 visualize what the code does**: walk through the code and draw the recursion tree (e.g. recursion problems)        
**5 what the code means**: what the code is supposed to do, e.g. print all pairs        
**6 count the iterations**:       
the first time through j runs n - 1 steps, the second time n - 2 steps ...       
n - 1 + n - 2  + ... 2 + 1 = n(n - 1) / 2        
**7 average work**: the work of inner loop varies across iterations, but we can think about the average iteration    

# Space Analysis       
break up the analysis and add all the time  
number of calls that exist simultaneously on the call stack        


<a name="dt" />

# Data structure
> A data structure is a way to store and organize data in order to facilitate access and modifications.       
No single data structure works well for all purposes       
array, linked list, hash table, tree (binary heap, binary search tree, red-black tree, 2-3 tree, b-tree)       
# ADT (Abstract Data Type)        
> A mathematical model of the data methods used to modify and access the data        
When designing an algorithm we use the behavior of the ADT without thinking of how it is implemented       
We have different implementations of the ADT, so we can optimize for performance      
list, stack, queue, priority queue, set, dictionary        

# 容器 Vector        
容器，就是可以容纳其他Java对象的对象。Java Collections Framework（JCF）为Java开发者提供了通用的容器，Java容器里只能放对象，对于基本类型（int, long, float, double等），需要将其包装成对象类型后（Integer, Long, Float, Double等）才能放到容器里。很多时候拆包装和解包装能够自动完成。这虽然会导致额外的性能和空间开销，但简化了设计和编程。

# 泛型（Generics）
Java容器能够容纳任何类型的对象，这一点表面上是通过泛型机制完成，泛型本身并不需要Java虚拟机的支持，只需要在编译阶段做一下简单的字符串替换即可。实质上Java的单继承机制才是保证这一特性的根本，因为所有的对象都是Object的子类，容器里只要能够存放Object对象就行了。
事实上，所有容器的内部存放的都是Object对象，泛型机制只是简化了编程，由编译器自动帮我们完成了强制类型转换而已。JDK 1.4以及之前版本不支持泛型，类型转换需要程序员显式完成。
```
//JDK 1.4 or before
ArrayList list = new ArrayList();
list.add(new String("Monday"));
list.add(new String("Tuesday"));
for(int i = 0; i < list.size(); i++){
    String weekday = (String)list.get(i);//显式类型转换
    System.out.println(weekday.toUpperCase());
}
//JDK 1.5 or latter
ArrayList<String> list = new ArrayList<String>();//参数化类型
list.add(new String("Monday"));
list.add(new String("Tuesday"));
for(int i = 0; i < list.size(); i++){
    String weekday = list.get(i);//隐式类型转换，编译器自动完成
    System.out.println(weekday.toUpperCase());
}
```
# 内存管理
跟C++复杂的内存管理机制不同，Java GC自动包揽了一切，Java程序并不需要处理令人头疼的内存问题，因此JCF并不像C++ STL那样需要专门的空间适配器（alloctor）。

另外，由于Java里对象都在堆上，且对象只能通过引用（reference，跟C++中的引用不是同一个概念，可以理解成经过包装后的指针）访问，容器里放的其实是对象的引用而不是对象本身，也就不存在C++容器的复制拷贝问题。

# 接口和实现（Interfaces and Implementations）
接口
为了规范容器的行为，统一设计，JCF定义了14种容器接口（collection interfaces），它们的关系如下图所示：
```
              Collection                                Map
           /       |      \                      /             \
     Set         List    Queue            SortedMap       ConcurrentMap
     |                /      \               |             |
  SortedSet   BlockingQueue  Deque     NavigableMap        |
     |                   \  /                   \       /
NavigableSet       BlockingDeque           cCncurrentNavigableMap 
                         |
                   TransferQueue

```
Map接口没有继承自Collection接口，因为Map表示的是关联式容器而不是集合。       
但Java为我们提供了从Map转换到Collection的方法，可以方便的将Map切换到集合视图。
Java提供了Queue接口，却没有Stack，这是因为Stack的功能已被JDK 1.6引入的Deque取代。          
static method operate or return collections          
Collections.addAll(C, 1, 2, 4)        
Collections.binarySearch(list, 42)       
Collections.fill(list, 'f')       
Collections.swap(C, i, j)    
Collections.min(C)
Collections.min(C, cmp)
Collections.max(C)
Collections.max(C, cmp)
Collections.reverse(list)
Collections.rotate(list, offset)
Collections.sort(C)
Collections.sort(C, cmp)

# 实现         
```
                                        Implementation
Interfaces       HashTable    Resizable Array     Balanced Tree      LinkedList     LinkedList + HashTable     
  Set             HashSet                           TreeSet                             LinkedHashSet
 List                          ArrayList                             LinkedList      
 Deque                         ArrayDeque                            LinkedList
  Map             HashMap                           TreeMap                              LinkedHashMap         
```


# 迭代器（Iterator）
跟C++ STL一样，JCF的迭代器（Iterator）为我们提供了遍历容器中元素的方法。相比STL的迭代器，JCF的迭代器更容易使用。                  
只有容器本身清楚容器里元素的组织方式，因此迭代器只能通过容器本身得到。每个容器都会通过内部类的形式实现自己的迭代器。          


<a name="list" />

## Linkedlist vs. Arraylist vs. Vector

+ Operations
  - LinkedList
    + get(index): O(n)
    + add(element): O(1)
    + add(index, element): O(n)
    + remove(index): O(n)
    + Iterator.remove(): O(1), main benefit
    + Iterator.add(element): O(1), main benefit
  - ArrayList
    + get(index): O(1), main benefit
    + add(element): O(1) amortized, worst case O(n) because need to resize array and copy
    + add(index, element): O(n-index) amortized, worst case O(n)
    + remove(index): O(n-index), remove last is O(1)
    + Iterator.remove(): O(n-index)
    + Iterator.add(element): O(n-index)

# List

## Iterator
- if structural change is made(add, remove, clear), iterator is no longer valid
- if iterator invokes its remove method, then iterator is still valid
- the main advantage of remove method from iterator is that Collection's remove method must first find the item to remove

## ArrayList
- advantage
  + calls to get and set take constant time
- disadvantage
  + insertion and removal might be expensive unless changes are made at the end of arraylist
  + inefficient for search
  + notation of capacity(size of underlying array)
- operation
  + get, set: O(1)
  + insertion(add to front) and removal: O(n)


## LinkedList
- advantage
  + insertion and removal is cheap(constant time), provided the position of the changes is known
- disadvantage
  + not easily indexable
  + calls to get and set might be expensive
  + inefficient for search
- operation
  + get, set: O(n)
  + insertion, removal: O(1)

## Stack
- operation
  + push: O(1)
  + pop: O(1)
- implementation
  + list: push is to add node to the front of list and pop is to remove from front of list
  + array: topOfStack is initialized to -1, when push, arr[topOfStack++]=element; when pop, return arr[--topOfStack]; use topOfStack==-1 to check if emtpy
- applications
  + balance symbols
  + postfix expression
  + infix to postfix conversion
  + method calls

## Queue
- idea
  + insertion is done at one end
  + deletion is doen at the other end
- operation
  + enqueue: O(1)
  + dequeue: O(1)


## Nested Class vs. Inner Class
- nested class
  + when make something a nested class, it is placed inside of another class which is the outer class
  + must use `static` to signify it is nested; without `static`, it would be inner class
  + nested class can be made private so that it is inaccessible from classes outside outer class
- inner class
  + when declare inner class, compiler adds implicit reference to outer class that caused the inner class's construction
  + The inner class is useful in a situation in which each inner class object is associated with exactly one instance of an outer class object. In such a case, the inner class object can never exist without having an outer class object with which to be associated
  

# Tree

## General trees
- representation
  + first child + next sibling for tree node
  
  ``` 
      class TreeNode{
         Object element;
         TreeNode firstChild;
         TreeNode nextSibling;
  ```
- traversal
  + preorder traversal
    - root->left->right
    - application in file system(list all files in directory)
    
     ```
     public void listAll(){
        listAll(0);
     }
     
     public void listAll(int depth){
        printFileName(depth);
        if(isDirectory()){
           for each file in the directory
               listAll(depth+1)
        }
     }
	 ```
  + postorder traversal
    - left->right->root
    - compute size of directory
    
    ```
    public int dirSize(){
        int totalSize = sizeOfFile();
        if(isDirectory()){
          for each file f in directory
              totalSize += c.dirSize()
        }
        return totalSize;
    }
   ```

 + levelorder traversal
   + inorder traversal
     - left->root->right

- application
  + file system


## Binary Tree

- overview
  + average depth is O(sqrt(N)), worst case depth is N-1
  + for binary search tree, average depth is O(logN)
- representation
   
  ``` 
  class BinaryNode{
     Object element;
     BinaryNode left;
     BinaryNode right;
  }
  ```
- application
  + expression tree
    - push operands to stack while reading
    - if see an operator, pop two trees(operands) from stack, build a new tree and push onto the stack

## Binary Search Tree

- overview
  + values in left subtree less than root value
  + values in right subtree larger than root value

- operations
  + time O(depth), for average depth, time O(logn)

- balance and self-adjusting


## AVL Tree

- overview
  + almost identical to binary search tree
  + for every node, height of left and right subtree differ at most 1

- rotation

## Splay Tree

## B-Tree


# Set and Map in Standard Libary

## Set

- overview
  + do not allow duplicate

- types
  + TreeSet(Sorted Set): worst time O(logn)

## Map

- overview
  + a collection of entries of keys and values
  + keys must be unique
  + several keys can be mapped to the same value
  + map does not provide iterator

- types
  + TreeMap(Sorted Map): keep keys in sorted order


# Hashing

- overview
  + perform insertion, deletion, searching in average O(1) time
  + print in sorted order in O(n) not supported
  + load factor: ratio of number of elements in the hash table to the table size

## hash function
  + determinism: given an input, always generate the same value
  + uniformity: map inputs as evenly as possible over its output range
  + defined range: desirable that outputs of hash function have fixed size
  + continuity: a hash function that is used to search for similar data must be as continuous as possible, two inputs differing a little should be mapped to nearly equal hash values
  + non-invertible: impossible to reconstruct input from hash value

## collisions
  + given inputs map to the same hash value
  + separate chaining
    - idea: keep a list elements that hash to the same value
    - operations
      + search: first determine which list to traverse and then search appropriate list
      + insertion: first check appropriate list to see whether element is already in place(if duplicates allowed, keep an extra field); if element is new, insert into the front of list because recently inserted elements are more likely to be used in the near future
    - disadvantage
      + using linkedlist
      + slow down time to allocate new cells
      + require implementation of another data structure
  + probing
    - hash function: h_i(x) = (hash(x) + f(i)) % TABLE_SIZE
    - types
      + linear probing
        - f(i) = i
        - primary clustering: as long as table is large enough, a free cell can always be found but might take a long time; when table is relatively empty, blocks of occupied cells start forming
        - insertions and unsuccessful search require the same number of probes
        - on average, successful search takes less time than unsuccessful search
      + quadratic probing
        - f(i) = i^2
        - eliminate the primary clustering
        - no guarantee finding free cell when table gets more than half full or even before if table size is not prime because at most half of the table can be used as alternative locations to resolve collisions
        - table size must be prime, otherwise insertion might fail
        - secondary hashing
          + solution by double hashing: f(i)=i*hash2(x)

## rehashing
  + when table gets too full, operations start taking too long
  + solution: build another table with twice size, compute new hash value for new table
  + running time: O(n)
  + options
    - rehash as soon as table is half full
    - rehash only when an insertion fails
    - rehash when table reaches a certain load factor

## hash tables with worst O(1) time



# Priority Queue(Heap)

- structure property
  + a heap is a binary tree that is completely filled(exception at the bottom level), the average height of complete binary tree is O(logN)
  + for any element in array position i
    - left child: 2i
    - right child: 2i+1
    - parent: floor(i/2)
  + heap consists of Comparable objects
- heap order property
  + smallest(largest) element at the root
  + min-heap: for every node X, key in the parent of X is <= key in X
  + order property ensures findMin() in O(1) time
- operations
  + insert()
    - create a hole in next available position, if order property not violated, done; otherwise, heapify up
    - time O(logN) if inserted element is new minimum(maximum)
  + deleteMin()
    - find minimum is easy
    - removing minimum will create a hole in the root, we must move last element X in the heap to correct position
    - put X in correct spot along a path from the root containing minimum children(heapify down)
    - time: worst O(logN), average O(logN)
  + decreaseKey()
    - lowers the value of item at position p by positive amount
    - if violate order property, heapify up
    - application: make something with higher priority
  + increaseKey()
    - increase the value of item at position p by positive amount
    - if violate order property, heapify down
    - application: scheduler drops the priority of a process that is consuming excessive CPU time
  + delete()
    - remove node at position p
    - first perform decreaseKey(p,infinity) then perform deleteMin()
    - application: process terminated by user
  + buildHeap()
    - done with N successive inserts
    - insert takes O(1) average, O(logN) worst
    - build takes O(N) average, O(NlogN) worst
- applications
  + selection problem
    - approach one(k smallest elements)
      + read N elements into array and buildHeap
      + perform k deleteMin()
      + time: buildHeap O(N), deleteMin O(logN), total is O(N+klogN)
    - approach two(k largest elements)
      + idea: at any time, maintain a set of k largest elements
      + read first k elements
      + when a new element is read, compare it with kth largest element Sk(Sk is the smallest element in set S)
        - if new element is larger, it replaces Sk
        - otherwise, do nothing
      + finally, return the smallest element in S
      + time: build with first k elements O(k), time to process remaining (N-k)O(logk), total is O(k+(N-k)logk) = O(Nlogk)
  + event simulation



Concept
+ Compare
  - Linkedlist
     + O(1) time insertions or removals using iterator, but only sequential access
     + finding a position in the linkedlist takes time O(n)
     + each element of linkedlist have more memory overhead because pointers need to be stored
     + linkedlist also implements queue interface which adds more methods such as offer(), peek(), poll()
  - Arraylist
     + fast random read access in O(1)
     + adding or removing element except at the end require shifting latter elements, if add more elements, need to allocate new array and copy old values
     + iterating over arraylist is technically faster
     + to avoid overhead of resizing, construct arraylist with initial capacity

+ Similarities
  - both are implementation of list interface
  - maintain elements in insertion order
  - non-synchronized, but can be made synchronized explicitly
  - if list is structurally modified after iterator is created, except through iterator's own remove or add method, iterator will throw exception

+ When to use which
  - frequent addition and deletion: linkedlist
  - frequent search: arraylist
  - less memory to store many elements: arraylist

+ Vector
  - almost identical to arraylist, but is synchronized
  - more overhead because of synchronization
  - still use arraylist because they can make it synchronized explicitly



<a name="map" />

## HashMap vs. TreeMap vs. HashTable vs. LinkedHashMap

+ Overview
  - HashMap: implemented as a hash table, no ordering on keys or values
  - TreeMap: implemented based on red-black tree, ordered by key
  - LinkedHashMap: preserves insertion order
  - HashTable: synchronized in constrast to HashMap

+ HashMap
  - operation
    + put(): average O(1), worst O(n) when collision
    + get(), remove(): O(1)
  - if key is self-defined objects, need to implement equals() and hashCode()
  - iteration order not predictable
  - does not allow two identical elements
    + equals(): return true if two references refer to the same object
    + hashCode(): return distinct integers for distinct objects
  - allow null keys and values

+ TreeMap
  - operation
    + put(), get(), remove(): worst O(logn)
  - sorted by keys
  - object for key has to implement Comparable interface
  - only allow values to be null

+ HashTable
  - HashMap is roughly equivalent to HashTable, except hashmap is not synchronized and permits null

+ LinkedHashMap
  - operation: see arraylist
  - subclass of HashMap
  - linkedlist preserves the insertion order
  - allow null keys and values


<a name="setlistmap" />

## Set vs. List vs. Map

+ Set
  - unordered collection
  - unique objects (!e1.equals(e2))
  - contains at most one null

+ List
  - ordered collection(sequence)
  - access by index and search
  - may contain duplicates
  - user has control over where element inserted

+ Map
  - object that maps keys to values
  - no duplicated allowed
  - a key can map to at most one value


<a name="search" />

## BST vs. HashTable

+ BST
  - insert and retrieve: O(logn)
  - store data sorted
  - no need to know size of input in advance
  - memory efficient: do not reserve more memory than they need to

+ HashTable
  - insert and retrieve: O(1)
  - elements stored unsorted
  - with more inputs, collisions may show up
  - need more space than input data if to avoid collision
  - need to know data size, otherwise might need to resize the table


<a name="graph" />

## BFS vs. DFS

- Overview
  + search algorithms for graphs and trees
  + used for unordered graph and tree
  + graph representation
    - adjacent list: space O(V+E)
    - adjacent matrix: space O(V^2)

- BFS
  + start with root node
  + scan each node in the each level
  + while traversing each level, decide if target is found
  
- DFS
  + start with root node
  + follow on branch as far as possible until target is found or hit a leaf node
  + if hit a leaf node, continue search at the nearest ancestor


- Comparison
  + memory
    - BFS uses a large amount of memory because need to store pointers to a level(serious problem if the tree is very wide)
    - DFS uses less memory because no need to store all child pointers at a level
  + depend on the data you search for
    - look for people alive in family tree: DFS because targets are likely to be on the bottom of the tree
    - look for people who died: BFS
  + implementation
    - BFS: queue

    ```
      procedure BFS(G,v)
         initialize a queue Q
         Q.push(v)
         label v as visited
         while Q is not empty
            v <- Q.pop()
            for all edges from v to w in adjacent(v)
                if w is not visited
                   Q.push(w)
                   label w as visited
    ```

    - DFS: stack
      + recursive

        ```
          procedure DFS(G,v)
             label v as visited
             for all edges from v to w in adjacent(v)
                 if w is not visited
                     DFS(G,w)
        ```
      + iterative

        ```
           procedure DFS(G,v)
              initialize stack S
              S.push(v)
              while S is not empty
                 v <- S.pop()
                 if v is not visited
                    label v as visited
                       for all edges from v to w in adjacent(v)
                           S.push(w)
        ```
  + solution
    - BFS: complete algorithm, give optimal solution
    - DFS: suboptimal solution
  + complexity
    - BFS: worst time O(V+E), worst space O(V)
    - DFS: worst time O(v+E), worst space O(V)


<a name="treegraph" />

## Tree vs. Graph

- tree is restricted form of a graph(directed acyclic graph)
- trees have direction(parent/child relationship)
- tree does not contain cycles
in trees, a child can only have one parent


Java concept
# Java Questions

Contents:

- [Keywords](#Keywords)
- [Concepts](#Concepts)
- [OOP](#OOP)
- [Collections](#Collections)
- [Threading](#Thread)


## Object Oriented

+ model organized around objects rather than actions and data rather than logic
+ based on the concept of "objects"
+ contain data in the form of fields(attributes)
+ code in the form of procedures(methods)
+ object's procedures can access and modify the data fields of the associated object

<a name="Keywords"/>

## Java Keywords
+ Access modifiers

  | modifier | access in same package | access in different package |
  | -------- | ---------------------- | --------------------------- |
  | private  |         no             |          no                 |
  | public   |         yes            |         yes                 |
  | default  |         yes            |          no                 |
  | protected|         yes            |     only if extend class    |  
  
+ `final` keyword
  - can be assigned to variable, method, class, object
  - if assigned
    - variable: behave like a constant and cannot change value
    - method: cannot be overridden in its child class
    - class: no other class can extend it
    - object: only instantiated once

+ `synchronized` keyword
   - provide lock on the object and prevent race condition
   - can be applied to static/non-static methods or block of code
   - only one thread at a time can access synchronized methods
   - if multiple threads, need to wait for execution complete
   
+ `volatile` keyword
   - volatile variable stored in main memory
   - every thread can access 
   - local copy updated from main memory
   - has performance issues
   
+ `static` variable
   - `static` cannot be used for class
   - everything declared as `static` is related to class not object
   - multiple objects of a class share the same instance of static variable
   
+ `static` method
   - can be accessed without creating the objects
   - use class name to access static method
   - static method can only access static variables and not local or global non-static variable: because if the class is not instantiated and therefore the variables are not initialized and cannot be accessed from a static method
   - static method can only call static methods and not non-static methods
   - non-static methods can call static methods
   
+ static class
  - class cannot be declared as static
  - class is static if all variables and methods are static and constructor is private, so the only way to access is to use class name 

+ `throw` keyword
  - throw exception manually
  - used when program fails the condition and wants to give warning
  - throw the exception from a method to the calling method
  - calling method can decide to handle exception or throw to its calling method

  
  
<a name="Concepts"/>

## Concepts
+ object vs. class
  - an object is an instance of a class
    + object refers to an actual instance of a class
    + every object must belong to a class
    + objects are created and then destroyed, only live in the program for limited time
  - objects have a lifespan but classes do not
    + properties of objects can change while they live
  
+ `static` and `instance` method
   - instance method
     - belong to the instance of a class and require the instance before it can be called
     - dynamic binding
     - JVM selects the method to invoke based on the type of object reference, known at run time 
   - static method
     - belong to the class itself
     - static binding 
     - JVM selects the method to invoke based on the actual class of the object, known at compile time
     
+ `abstract` class and `interface`
   - abstract class
     + contain at least one abstract method
     + can contain numbers of concrete methods
     + variable can be `public`, `private`,`protected`, `default`, or constants
     + a class can only extend one abstract class
     + not compulsory to implement all methods
     + if want to add a new feature, simply implement in the abstract class and call it from subclass
   - interface
     + only contain abstract methods
     + variable is by default `public final`, only has constants
     + a class can implement multiple interfaces
     + compulsory to implement all methods
     + if want to add a new feature, need to implement the method in all classes implementing the interface
     
+ `instanceof` and `isInstance(Object obj)`
   - `instacneof` is a keyword but `isInstance()` is a method
   - `instanceof` check whether the object is type of particular class or subclass
   - `isInstance()` only used to identify if object is of a particular class
   
+ pass by value and pass by reference
  - Java only supports pass by value, actual value is passed
  - Java passes the references by value, the pointer to the object is passed as value
  - references passed to the method are actually copies of the original references
  
+ `==` and `equals()`
  - `==` is used to compare the references of the objects
  - `equals()` can compare the values of two objects
  
+ `StringBuffer` and `StringBuild`
  - `StringBuffer` is synchronized but `StringBuild` is not
  
+ `final`, `finally`,`finalize()`
  - `final`: a final variable acts like constant, a final method cannot be overridden, a final class is immutable
  - `finally`: handles exception, clean up after try block
  - `finalize()`: method helps in garbage collection, invoked before an object is discarded by the garbage collector, allowing it to clean up its state
  
+ static block and init block
  - static block is loaded when class is loaded by JVM for the first time
  - init block is loaded every time the class is loaded
+ object reflections
  - provide a way to get reflective information of class and object
  - perform operations such as
    + get information about methods and fields present inside the class at runtime
    + get a new instance of a class
    + get and set object fields directly by getting field reference, regardless what the access modifier is
  - advantage
    + help in observing or manipulating runtime behavior
    + help in debugging or testing programs
    + can call method by name when we do not know the method in advance  
  
  
<a name="OOP"/>

## OOP
+ polymorphism
  - define more than one function with the same name
  - compile time polymorphism(overloading) and runtime polymorphism(overriding)
  - method override: a class method has same name and signature as a method in parent class, JVM determines the proper method to call at runtime
  - method overloading: method with same name but different signature, determined at compile time
  
+ inheritance
  - allow a child class to inherit some properties from its parent class
  - use `extends` keyword
  - only public and protected access modifiers can be accessed in child class
  
+ multiple inheritance
  - Java does not support multiple inheritance
  - diamond problem
  - use of multiple interfaces (or extend a class and implement some interfaces)
  
    ```
      interface A{
         add();
      }
      interface B{
         add();
      }
      class C implements A,B{
         add();
      }
     ```
+ abstraction
  - convert real world objects in terms of class
  
+ encapsulation
  - achieved by combining the methods and attribute into a class
  - class acting like a container encapsulation the properties
  - hide how things work and expose the user requests
  

<a name="Collections"/>

## Collections
+ ArrayList and vector
  - synchronization
    + ArrayList is not thread-safe but vector is 
    + each method in vector class is surrounded by a synchronized block
  - data growth
    + both use arrays to store contents
    + enlarge array if not enough space
  - performance
    + vector is slower than arraylist because of thread-safe
    
+ Sort objects in lists
  - implement Comparable interface for the object class and override compareTo() method
  - if object class is a jar file, create Comparator and override compare() method
  - call Collection.sort()
  
+ HashMap and HashTable
  - HashMap is not synchronized but HashTable is
  - use Iterator for HashMap(fail-safe) and enumerator for Hashtable(not fail-safe)
  - HashMap allows null values and only one null key; Hashtable does not allow null key or null value
  
+ List interface
  - ArrayList
    + resizable array implementation
    + dynamic size
    + not thread-safe
  - Vector
    + ArrayList implementation
    + thread-safe
  - LinkedList
    + also implements Queue interface
    + FIFO
    + faster for insertion and deletion
    
+ Set interface
  - SortedSet
    + interface extends Set
    + allow data to be sorted
    + all elements inserted must implement Comparator or Comparable interface
  - TreeSet
    + implementation of SortedSet interface
    + O(logn) time for add, remove, contains operations
    + not synchronized
  - HashSet
    + implements Set interface
    + back up by hash table
    + no guarantee on constant order
    + allow null element
    + O(1) time for add,remove,contains
    
+ Arrays and ArrayList
  - arrays are fixed size but ArrayLists are dynamic
  - elements in the array list can be added or removed at runtime
  - array contains elements of same type but arraylist can contain elements of different type
  
+ ArrayList and LinkedList
  - both fast in insertion, inserting into arraylist and into first position of linkedlist takes O(1) time
  - random lookup in ArrayList is fast, but slow for LinkedList
  - remove is slow for ArrayList(elements need to be shifted) but fast for LinkedList
  
+ Advantage of iterator
   - used when no clue about object type
   - iterator allows updates
   
+ Preferred declaration
  - `List<String> list = new ArrayList<String>()` not `ArrayList<String> list = new ArrayList<String>()`
  - because function may take List as parameter
  - more flexible
  
+ Iterator access and index access
  - insert,update,or delete is faster for iterator access for elements in between the structure
  - insert,update,or delete is faster for index access for elements at the end
  - search is fast for index access
  

<a name="Thread" />

## Threading

+ Thread vs. Process
  - definition
    + process: executing instance of an application
    + thread: a path of execution within a process
  - relationship
    + a process can contain multiple threads
    + thread considered as lightweight process
  - comparison
    + thread for small tasks, process for heavy tasks
    + thread within the same process share the same address space(allow threads to read and write data to the same structures and variables, allow communication between threads), but different processes do not
    + threads are easier to create than processes because they do not require a separate address space
    + multi-threading: be careful that threads share structures that should be modified by one thread at a time
    + processes are independent of each other