Array is a data structure for storage at continuous locations, each element is indexed by continuous int number.
It supports location, insertion, deletion, iteration and search operation.

Properties:
* no holes (no gap after removing an element)
* fixed size (after initialization)
* O(1) time to locate any element,return A[i]
* O(1) time to add or remove at the end
* O(n) time to add and remove at any arbitrary location (begin, middle).
    We shift all elements over one spot to create/remove a hole at the indicated index, 
    if the index is out of boundary, throw new IndexOutOfBoundsException("out of bounds with index: " +i)
* O(n) time to search in unsorted array and O(logn)to search in sorted array
* O(n) time to  iterate an array

Operations:
- locate O(1), return arr[i]
- equals: 
- copying(cloning), worst space complexity: O(n)
- in java,  Array类所存储的元素只能是primitive或实例的引用(reference),占用内存的地址大小是一个字节(byte)， 当数组需要保存实例时，它所保存的，只是指向那个实例的一个引用地址，而不是该实例本身。


**copy: shallow copy vs deep copy **(http://stackoverflow.com/questions/6182565/deep-copy-shallow- copy-clone)
shallow copy: copy reference (default) for objects (not the content), and the value for primitive numbers
deep copy: copy the content, not the reference. After modifying the copied value, the original array won't change
in java, 3 shallow copy method
    - Arrays.copyOf(AnyType[] arr, int len)
    - System.arraycopy(AnyType[] ore, int start, AnyType[] dest, int end, it len) //allocate new space
    - arr.clone()//allocate new space

**equal vs deepequal vs Arrays.deepEquals()**
equals && “==”
- array1.equals(array2) or array1 == array2 indicate that the reference is the same

Arrays.equals() and Arrays.deepEquals() check if each element and order is the same (object identity)
- Arrays.equals()
    - Arrays.equals(array1,array2) compares the same elements in the same order of the two arrays,
    - not useful for nested arrays, so we can only use deepEquals for nested array
- Arrays.deepEquals()
    - Arrays.deepEquals(array1, array2) does the same job as Arrays.equals() but works with nested arrays.
    - the content values are all the same,

**Sort:**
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