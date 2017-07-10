LinkedList        
search O(n) time, insert/delete a node O(1) time       
Single Linked List Class       
each node has a field variable to store value and a next pointer to the next node         
size(): Returns the number of elements in the list    
isEmpty(): Return true if the list is empty and false otherwise     
first(): Return (but not remove) the first element in the list      
last(): Return (bu does not remove) the last element in the list      
addFirst(e): Adds a new element to the front of the list     
addLast(e): Adds a new element to the end of the list        
removeFirst(): Removes and return the first element of the list     

Double Linked List Class       
each node has a field variable to store value and a next/previous pointer to the next/previous node         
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
add(element),        
add(index, element)        
addAll(C), addAll(index, C)
contains(element)
get(index)
indexOf(element),
isEmpty()
iterator()
listIterator()
remove(index)
remove(element)
removeAll(C)
retainAll(C)
set(index, value)
subList(i,j)
toArray()
toString(), list of 1 -> 2 -> 3 => [1, 2, 3]          
**note** both add(element) and remove(index) are not supported by Arrays.asList()           


# ArrayList

# 总体介绍
*ArrayList*实现了*List*接口，是顺序容器，即元素存放的数据与放进去的顺序相同，允许放入`null`元素，底层通过**数组实现**。除该类未实现同步外，其余跟*Vector*大致相同。每个*ArrayList*都有一个容量（capacity），表示底层数组的实际大小，容器内存储元素的个数不能多于当前容量。当向容器中添加元素时，如果容量不足，容器会自动增大底层数组的大小。前面已经提过，Java泛型只是编译器提供的语法糖，所以这里的数组是一个Object数组，以便能够容纳任何类型的对象。

size(), isEmpty(), get(), set()方法均能在常数时间内完成，add()方法的时间开销跟插入位置有关，addAll()方法的时间开销跟添加元素的个数成正比。其余方法大都是线性时间。

为追求效率，ArrayList没有实现同步（synchronized），如果需要多个线程并发访问，用户可以手动同步，也可使用Vector替代。

# 方法剖析
## set()
既然底层是一个数组*ArrayList*的`set()`方法也就变得非常简单，直接对数组的指定位置赋值即可。
```java
public E set(int index, E element) {
    rangeCheck(index);//下标越界检查
    E oldValue = elementData(index);
    elementData[index] = element;//赋值到指定位置，复制的仅仅是引用
    return oldValue;
}
```

## get()
`get()`方法同样很简单，唯一要注意的是由于底层数组是Object[]，得到元素后需要进行类型转换。
```java
public E get(int index) {
    rangeCheck(index);
    return (E) elementData[index];//注意类型转换
}
```

## add()
跟C++ 的*vector*不同，*ArrayList*没有`push_back()`方法，对应的方法是`add(E e)`，*ArrayList*也没有`insert()`方法，对应的方法是`add(int index, E e)`。这两个方法都是向容器中添加新元素，这可能会导致*capacity*不足，因此在添加元素之前，都需要进行剩余空间检查，如果需要则自动扩容。扩容操作最终是通过`grow()`方法完成的。
```java
private void grow(int minCapacity) {
    int oldCapacity = elementData.length;
    int newCapacity = oldCapacity + (oldCapacity >> 1);//原来的1.5倍
    if (newCapacity - minCapacity < 0)
        newCapacity = minCapacity;
    if (newCapacity - MAX_ARRAY_SIZE > 0)
        newCapacity = hugeCapacity(minCapacity);
    elementData = Arrays.copyOf(elementData, newCapacity);//扩展空间并复制
}
```
由于Java GC自动管理了内存，这里也就不需要考虑源数组释放的问题。
`add(int index, E e)`需要先对元素进行移动，然后完成插入操作，也就意味着该方法有着线性的时间复杂度。

## addAll()
`addAll()`方法能够一次添加多个元素，根据位置不同也有两个把本，一个是在末尾添加的`addAll(Collection<? extends E> c)`方法，一个是从指定位置开始插入的`addAll(int index, Collection<? extends E> c)`方法。跟`add()`方法类似，在插入之前也需要进行空间检查，如果需要则自动扩容；如果从指定位置插入，也会存在移动元素的情况。
`addAll()`的时间复杂度不仅跟插入元素的多少有关，也跟插入的位置相关。

## remove()
`remove()`方法也有两个版本，一个是`remove(int index)`删除指定位置的元素，另一个是`remove(Object o)`删除第一个满足`o.equals(elementData[index])`的元素。删除操作是`add()`操作的逆过程，需要将删除点之后的元素向前移动一个位置。需要注意的是为了让GC起作用，必须显式的为最后一个位置赋`null`值。
```java
public E remove(int index) {
    rangeCheck(index);
    modCount++;
    E oldValue = elementData(index);
    int numMoved = size - index - 1;
    if (numMoved > 0)
        System.arraycopy(elementData, index+1, elementData, index, numMoved);
    elementData[--size] = null; //清除该位置的引用，让GC起作用
    return oldValue;
}
```
关于Java GC这里需要特别说明一下，**有了垃圾收集器并不意味着一定不会有内存泄漏**。对象能否被GC的依据是是否还有引用指向它，上面代码中如果不手动赋`null`值，除非对应的位置被其他元素覆盖，否则原来的对象就一直不会被回收。        

# LinkedList
# 总体介绍
*LinkedList*同时实现了*List*接口和*Deque*接口，也就是说它既可以看作一个顺序容器，又可以看作一个队列（*Queue*），同时又可以看作一个栈（*Stack*）。当你需要使用栈或者队列时，可以考虑使用*LinkedList*，一方面是因为Java官方已经声明不建议使用*Stack*类，而且Java里根本没有一个叫做*Queue*的类（它是个接口名字）。关于栈或队列，现在的首选是*ArrayDeque*，它有着比*LinkedList*（当作栈或队列使用时）有着更好的性能。
   
*LinkedList*底层**通过双向链表实现**，本节将着重讲解插入和删除元素时双向链表的维护过程，也即是之间解跟*List*接口相关的函数。双向链表的每个节点用内部类*Node*表示。*LinkedList*通过`first`和`last`引用分别指向链表的第一个和最后一个元素。注意这里没有所谓的哑元，当链表为空的时候`first`和`last`都指向`null`。

```Java
//Node内部类
private static class Node<E> {
    E item;
    Node<E> next;
    Node<E> prev;
    Node(Node<E> prev, E element, Node<E> next) {
        this.item = element;
        this.next = next;
        this.prev = prev;
    }
}
```

*LinkedList*的实现方式决定了所有跟下标相关的操作都是线性时间，而在首段或者末尾删除元素只需要常数时间。为追求效率*LinkedList*没有实现同步（synchronized），如果需要多个线程并发访问，可以先采用`Collections.synchronizedList()`方法对其进行包装。

# 方法剖析
## add()
*add()*方法有两个版本，一个是`add(E e)`，该方法在*LinkedList*的末尾插入元素，因为有`last`指向链表末尾，在末尾插入元素的花费是常数时间。只需要简单修改几个相关引用即可；另一个是`add(int index, E element)`，该方法是在指定下表处插入元素，需要先通过线性查找找到具体位置，然后修改相关引用完成插入操作。      
```Java
//add(E e)
public boolean add(E e) {
    final Node<E> l = last;
    final Node<E> newNode = new Node<>(l, e, null);
    last = newNode;
    if (l == null)
        first = newNode;//原来链表为空，这是插入的第一个元素
    else
        l.next = newNode;
    size++;
    return true;
}
```

`add(int index, E element)`的逻辑稍显复杂，可以分成两部，1.先根据index找到要插入的位置；2.修改引用，完成插入操作。
```Java
//add(int index, E element)
public void add(int index, E element) {
	checkPositionIndex(index);//index >= 0 && index <= size;
	if (index == size)//插入位置是末尾，包括列表为空的情况
        add(element);
    else{
    	Node<E> succ = node(index);//1.先根据index找到要插入的位置
        //2.修改引用，完成插入操作。
        final Node<E> pred = succ.prev;
        final Node<E> newNode = new Node<>(pred, e, succ);
        succ.prev = newNode;
        if (pred == null)//插入位置为0
            first = newNode;
        else
            pred.next = newNode;
        size++;
    }
}
```
上面代码中的`node(int index)`函数有一点小小的trick，因为链表双向的，可以从开始往后找，也可以从结尾往前找，具体朝那个方向找取决于条件`index < (size >> 1)`，也即是index是靠近前端还是后端。

## remove()
`remove()`方法也有两个版本，一个是删除跟指定元素相等的第一个元素`remove(Object o)`，另一个是删除指定下标处的元素`remove(int index)`。

两个删除操作都要1.先找到要删除元素的引用，2.修改相关引用，完成删除操作。在寻找被删元素引用的时候`remove(Object o)`调用的是元素的`equals`方法，而`remove(int index)`使用的是下标计数，两种方式都是线性时间复杂度。在步骤2中，两个`revome()`方法都是通过`unlink(Node<E> x)`方法完成的。这里需要考虑删除元素是第一个或者最后一个时的边界情况。
```Java
//unlink(Node<E> x)，删除一个Node
E unlink(Node<E> x) {
    final E element = x.item;
    final Node<E> next = x.next;
    final Node<E> prev = x.prev;
    if (prev == null) {//删除的是第一个元素
        first = next;
    } else {
        prev.next = next;
        x.prev = null;
    }
    if (next == null) {//删除的是最后一个元素
        last = prev;
    } else {
        next.prev = prev;
        x.next = null;
    }
    x.item = null;//let GC work
    size--;
    return element;
}
```

# get()
`get(int index)`得到指定下标处元素的引用，通过调用上文中提到的`node(int index)`方法实现。
```Java
public E get(int index) {
    checkElementIndex(index);//index >= 0 && index < size;
    return node(index).item;
}
```

# set()
`set(int index, E element)`方法将指定下标处的元素修改成指定值，也是先通过`node(int index)`找到对应下表元素的引用，然后修改`Node`中`item`的值。
```Java
public E set(int index, E element) {
    checkElementIndex(index);
    Node<E> x = node(index);
    E oldVal = x.item;
    x.item = element;//替换新值
    return oldVal;
}
```
ArrayList vs LinkedList (implementations of the List interface)                     
ArrayList is dynamicallly resized array, and LinkedList is a doubly linked list.              
add(0, x) takes O(n) time on ArrayList, but O(1) time on LinkedList          
  
## Tricks for solving problems of LinkedList            
use dummy node in operations on the head node              
use slow and fast pointers at a different speed to iterate a list to find a specific node             
to reverse a list, when iterating a loop list, each time we just deal with the current node's next node        

### Basic operation to modify the single linked list            
modify the node whose next node will be affected           
basic operation to modify the double linked list        
consider the node whose previous node will be affected           

举例如下：

void delNode(ListNode *prev) {
  ListNode *curr = prev->next;
  // 删除curr节点只会使prev节点的next受到影响
  prev->next = curr->next;    
  delete curr;    // 清理trash指针
}          
注：操作链表时务必注意边界条件：curr == head, curr == tail 或者 curr == NULL

两种存储方式
顺序存储结构：随机读取，访问时是 O(1)
链式存储结构：插入和删除 O(1)，访问时最坏是 O(n)
分类（根据指针域）
单向链表
双向链表
循环链表
反转链表

访问某个节点 curt.next 时，要检验 curt 是否为 null
要把反转后的最后一个节点（即第一个节点）指向 null
删除某个节点

由于需要知道前继节点的信息，而前继节点可能会导致表头产生变化，所以需要一些技巧 Dummy Node
链表指针的鲁棒性
访问某个节点 curt.next 时，要检验 curt 是否为 null
全部操作结束后，判断是否有环；若有，则置其中一端为 null
Dummy Node

是一个虚拟节点 dummy.next = head
针对单向链表没有前向指针的问题，保证链表的 head 不会在删除操作中丢失
也可以用来进行 head 节点（但比较少见）
当链表的 head 可能有变化时，使用 dummy node 可以简化代码，最后返回 dummy.next 即可
快慢指针

快慢指的是指针向前移动的步长，一般来说，快指针每次移动 2，慢指针每次移动 1
主要有两个应用
快速找出未知长度单链表的中间节点
设置两个指针 *fast 和 *slow 都指向头节点
*fast 移动速度是 *slow 的两倍
*fast 指向末尾节点时，*slow 正好就在中间
判断单链表是否有环
设置两个指针 *fast 和 *slow 都指向头节点
*fast 移动速度是 *slow 的两倍
如果 *fast == null 说明该单链表不是循环链表
如果 *fast == *slow 说明该链表是循环链表
其他应用
找倒数第 N 个节点
设置两个指针 *fast 和 *slow 都指向头节点
*fast 先移动 N 步，然后两个指针一起前进
*fast 到达末尾时，*slow 即为倒数第 N 个节点
工具箱

“对于利用链表解决问题，而非解构链表的问题，可以考虑使用标准库。

对C++，

双链表(Doubly linked list)的实现类是std::list<T>.

常用iterator： begin(), end(), rbegin(), rend().

常用函数:

empty(), size(), push_back(T value), pop_back(T value);
erase(iterator pos), insert(iterator pos, T value);
对于Java,

双链表的实现类是 LinkedList<E>

常用函数：

add(E e), add(int index, E element), remove(int index),
addAll(Collection<? Extends E> c),  get(int index),          
convert other collections to list      
set to list: Set<String> set = new HashSet<String>(), return new ArrayList<String>(set)        
values of map to list:         