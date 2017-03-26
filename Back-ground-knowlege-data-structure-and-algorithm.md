Array is a data structure for storage at continuous locations, each element is indexed by continuous int number.
It suports location, insertion, deletion,iteration and search operation.
We must initialize an array with the fixed length. 

Properties:
- fixed size
- constant time access to any element,
- constant time to add or remove at the end
- linear time to add and remove at any arbitrary location (begin, middle).
- following the removal are shifted back one spot. Similarly, when adding an element, we do not simply overwrite existing data. Instead, we shift all elements over one spot, creating a hole at the indicated index, and then plug this hole with the data to be inserted
- there are no holes in the array. This means removing an element does not leave a gap

Operations:
- insert(O(n)), arr[i] = newElem, shift the remaining elements right by one step //此时有可能溢出，根据需要设计此时的反应，比如抛出异常
- deletion(O(n))
    - The time complexity to delete the element at index i from an array of length n is O(n − i)
    - if not constrain on order keeping, we can just switch the value to be deleted with the last number in the array, at the same time, we decrement the array size
    - public int remove(int i) throws IndexOutOfBoundsException{
        - if (i < 0 || i >= numEntries) throw new IndexOutOfBoundsException("Invalid index: “ +i)
- searching(sorted: O(log n), unsorted: O(n)
- iteration O(n): use for loop/while loop
- locate O(1), return arr[i]
- equals: Arrays.equals() and Arrays.deepEquals() (check if each element and order is the same)
- copying(cloning), worst space complexity: O(n)
- in java,  Array类所存储的元素只能是primitive或实例的引用(reference),占用内存的地址大小是一个字节(byte)， 当数组需要保存实例时，它所保存的，只是指向那个实例的一个引用地址，而不是该实例本身。

ArrayList & Resizable Arrays
ArrayList: array-like data structure offers dynamic resizing, providing O(1) access
         when array is full, double its size
         (doubling takes O(n) time, happens so rarely that its amortized insertion time is O(1))
         Insertion N elements takes O(N) work total. each insertion is O(1) on average, some insertions take O(N) time in worst case

StringBuilder
concatenate a list of strings, on each concatenation, a new copy of the string is created, and the two strings are copied over, character by character. x + 2x +…+nx = O(xn^2)
StringBuilder can avoid this problem, simply create a resizable array of all the string, copy them back to a string only when necessary
amortized time: insertion into a full array can be handled by resizing, allocating a new array with additional memory and copying over the entries from the original array. This increases the worst case time, but if the new array has constant factor larger than the original array, the average time for insertion is constant since resizing is infrequent

copy: shallow copy vs deep copy http://stackoverflow.com/questions/6182565/deep-copy-shallow- copy-clone
新复制的数组各元素，在默认情况下，复制的也是相应实例的引用，两个引用指向一个地址。此时，任何一个数组操作改变了那个地址的实例内容，另一个数组的对应元素也会相应变化。这种情况下，数组元素指向的实际内容，也就是该实例，其实并没有被“复制”，被复制的只是它的引用。这种复制，叫做“浅复制”（Shallow Copy）。 如果我们希望真的复制所有元素对应的实例，修改一个数组元素对应的实例时，另一个数组元素对应的实例不变，我们就需要使用“深复制”（Deep Copy）。它和”浅复制“的区别就在于，新的数组里面的实例，内容和复制时旧数组对应的实例是一样的，但却是新的一块内存下声明的新实例。修改旧实例时，新数组的内容不会改变。
shallow copy: only primitive and reference, not objects

- e.g.int[] data; f(int[] values) {data = values;}
-  can lead to unpleasant side effects if the elements of values are changed via some other reference.
- String[] a2 = a1.clone(); 虽然本质是pass by reference, 但是因为string的invariable/immutable,所以功能看起来像 pass by value
- in java, 3 shallow copy method
    - Arrays.copyOf(AnyType[] arr, int len)
    - System.arraycopy(AnyType[] ore, int start, AnyType[] dest, int end, it len)，声明一个新的数组，占用一块新的内存
    - arr.clone()声明新数组

deep copy: just copy the content (objects), not the reference, once we change the copied value, the original array not change

- e.g int[] values = new int[data.length], values[i] = data[i]
- Changes to the array values refers to will not result in changes to the array data refers to.

copy a value vs copy an object

equal vs deepequal vs Arrays.deepEquals()
equals && “==”

- array1.equals(array2) is array1 the same as array2: the same reference
- same as array1 == array2, the reference is the same;

in Java, for arrays, equality is determined by object identity

- Arrays.equals()

    - Arrays.equals(array1,array2) compares the the same elements in the same order of the two arrays,
    - 不能用在 nested arrays, so we can only use deepEquals for nested array
- Arrays.deepEquals()

    - Arrays.deepEquals(array1, array2) does the same job as Arrays.equals()but also works with nested arrays.
    - the content values are all the same,

examples:
String[] firstArray = {“a”, “b”, “c”}; String[] secondArray = {“a”, “b”, “c”}; //firstArray and secondArray are distinct objects.
System.out.println("Are they equal 1 ? " + firstArray.equals(secondArray) ); //reference
System.out.println("Are they equal 2 ? " + Objects.equals(firstArray, secondArray) );//reference
System.out.println("Are they deepEqual 1? " + Arrays.deepEquals(firstArray, secondArray) ); //Arrays.deepEquals
System.out.println("Are they deepEqual 2? " + Objects.deepEquals(firstArray, secondArray) )
will return
Are they equal 1 ? false
Are they equal 2 ? false
Are they deepEqual 1? true
Are they deepEqual 2? true
Doing String[] secondArray = firstArray instead will therefore return true for all four tests.

Sort:
Collections.sort(): merge sort:iterative mergesort that requires far fewer than n lg(n) comparisons
Arrays.sort(a) Dual-Pivot quick sort

Java library:
initialization: int[] arr = new int[] {1,2,3}; int[][] arr = new int[3][];
length: arr. length

- arrayList, list.size(), string, s.length()

static utility methods:
Arrays.asList()

- Returns a fixed-size list backed by the specified array
- List<String> stooges = Arrays.asList("Larry", "Moe", "Curly”) (only element of array)

Arrays.binarySearch(A, 641)

- search the sorted array A for value x, returning the index found , else the index of wirer it could be inserted while maintaining the sorted order

Arrays.copyOf(Type[] A, int n)

- return an array of size n such that the first k elements of their array are copied from a, where k = min(n,A.length)
- if n > A.length, then the last n - A.length element in this array will be padded with default values, 0 for an array of int and null for array of objects

Arrays.copyOfRange(A,s,t)

- returns an array of size t - s such that the elements of this array are copied in order from A[s] to A[t-1], where s < t, padded as with copy() if t > A.length

Arrays.equals(A,B)

- return true if A and B have the same number of elements and every corresponding pair of elements in the two arrays are equal. A and B have the same values in the same order

Arrays.fill(A, 0)

- store x in every cell of array A, provided the type of array A is defined so that it is allowed to store the value x

Arrays.sort(A)

- sort the array based on a natural ordering of its elements, which must be comparable
- using …sort

Arrays.sort(array, Collections.reverseOrder());
Arrays.toString(A)

- (System.out.print(Arrays.toString(arr)))
- return a String representation of the array A, beginning with [, ending with ], and with elements of A displayed separated by string ", “.
- The string representation of element A[i] is obtained using String.valueOf(A[i]), which returns the string “null” for null reference and otherwise calls a[i].toString

ArrayList A[Enum]

D

Enum
public static enum Color{RED, WHITE, BLUE};
java.lang.Enum.ordinal() method returns the ordinal of this enumeration constant (its position in its enum declaration, where the initial constant is assigned an ordinal of zero).
List<Color> A, A.get(index1).ordinal() < A.get(index2).ordinal()

RandomNumber Generation
import java.util.Random()
generate next from the current number, the place to start is seed, use setSeed() method
next = (a * cur + b) % n
nextBoolean(), nextDouble(0.0-1.0), nextInt(), nextInt(n) (0-n), setSeed(s) (long s)

Conversion between Strings and Character Arrays
string to char array: s.toCharArray()
char array to string: new String(A)

subtract wo characters get an integer (separation distance in the encoding)
enum Color {RED, BLUE…}
List<Color> A,
A.get(i).ordial
Collections.swap(A, i,j)
List<Integer> result =  new ArrayList<>(Collections.nCopies(num1.size() + num2.size(), 0)
result.set(0,result.get(0)*sign)
result.add(0,1)
result = result.subList(2, result.size())
result.get(i-1).equals(A.get(i))
for a list
Collections.sort(list ,Collections.reverseOrder());