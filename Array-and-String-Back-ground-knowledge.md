## Array
Array is a data structure for storage at continuous locations, each element is indexed by continuous int number.
It supports location, insertion, deletion, iteration and search operation.

## Properties
* no holes (no gap after removing an element)
* fixed size (after initialization)
* O(1) time to retrieve or update any element A[i]
* O(1) time to add or remove at the end
* O(n) time to add and remove at any arbitrary location (begin, middle).
    We shift all elements over one spot to create/remove a hole at the indicated index,
    if the index is out of boundary, throw new IndexOutOfBoundsException("out of bounds with index: " +i)
* O(n) time to search in unsorted array and O(logn)to search in sorted array
* O(n) time to  iterate an array

### resizing handle the insertion an item to a full array
- allocate a new array with additional memory and copy over the entries from the original array
- worst case runtime: O(n)
- average time for insertion is O(1) because the resizing is infrequent 
### **copy: shallow copy vs deep copy**     
A copy of an object has its own state and that, once made, the copy is independent of the original. However, when objects have fields that are reference variables pointing to auxiliary objects, it depends whether a copy has a corresponding field that refers to the same auxiliary object, or to a new copy of that auxiliary object.    
Universal **Object** superclass defines a method **clone**, which can be used to produce what is known as a **shallow copy** of an object. This uses the standard assignment semantics to assign the value of each field of the new object equal to the corresponding field of the existing object that is being copied.  
* **shallow copy** : copy reference (default) for objects (not the content), and the value for primitive numbers  
  * If the field is a reference type, an initialization of duplicate.field = original.field causes the field of the new object to refer to the same underlying instance as the field of the original object.     
  * Java intentionally disables use of the **clone**() method by declaring it as protected, and by having it throw a **CloneNotSupportException** when called. The author must explicitly declare support for cloning by formally declaring that the class implements the **Cloneable** interface   
* **deep copy** : copy the content, not the reference. After modifying the copied value, the original array won't change

- **3 shallow copy method in java**
    - Arrays.copyOf(AnyType[] arr, int len)
    - System.arraycopy(AnyType[] ore, int start, AnyType[] dest, int end, it len) //allocate new space
    - arr.clone()//allocate new space

### Equivalence Testing with Arrays: equal vs deepequal vs Arrays.deepEquals()     
**a == b**: Test if a and b refer to the same underlying array instance    
**a.equals(b)**: identical to a == b, Arrays are not a true class type and do not override the Object.equals method     
**Arrays.equal(a,b)**:     
return true if the arrays have the same length and all pairs of corresponding elements are equal to each other.     
**if the array elements are primitives**, then it uses the standard == to compare values        
**if the elements are a reference type**, then it makes pairwise comparisons a[k].equals(b[k]) in evaluating the    equivalence       
mltidimensional array in Java: one-dimensional arrays nested inside a common one-dimensional array    
**problem:** ~ compound objects are made up of other objects~ it brings up the question of where a compound object begins and ends     
a call to java.tuil.Arrays.equals(a, b), where a and b are 2-dimensional array with same entries, will return false: it tests a[k].equals(b[k]), which invokes the Object class's definition of equals     
**Arrays.deepEquals(array1, array2)** is identical to Arrays.equals() except when the elements of array1 and array2 are themselves arrays, in which case it calls Arrays.deepEquals(array1[k], array2[k]) for corresponding entries, rather than array1[k].equals(array2[k])
- **equals && “==”:**
    - array1.equals(array2) or array1 == array2 indicate that the reference is the same
- **Arrays.equals() and Arrays.deepEquals()** check if each element and order is the same (object
    - identity)Arrays.equals(Arrays.equals(array1,array2) compares the same elements in the same order of the two arrays,
    - not useful for nested arrays, so we can only use deepEquals for nested array
- **Arrays.deepEquals()**
    - Arrays.deepEquals(array1, array2) does the same job as Arrays.equals() but works with nested arrays.
    - the content values are all the same,
**Sort:**
Collections.sort(): merge sort:iterative mergesort that requires far fewer than n lg(n) comparisons
Arrays.sort(a) Dual-Pivot quick sort

### Java library
- **initialization:** int[] arr = new int[] {1,2,3}; int[][] arr = new int[3][];
- **length**: arr.length (arrayList: list.size(), string: s.length())
static utility methods:    
   
_**transform array to ArrayList**_      
Arrays.asList() returns a fixed-size list backed by the specified array
     List<String> stooges = Arrays.asList("Larry", "Moe", "Curly”) (only element of array)     
Arrays.asList()返回Arrays里面内嵌的private static类， 不是Java.uitl.ArrayList     
_**transform ArrayList to arra**_    
Element[] array = new Element[] {new Element(1), new Element(2), new Element(3)};
List<Elment> list = Arrays.asList(array)     
ArrayList<Element> arraylist = new ArrayList<Element>(Arrays.asList(array))
- **Arrays.binarySearch(A, x)**
     - search the sorted array A for value x, returning the index found, else the index where it could be inserted while maintaining the sorted order
- **Arrays.copyOf(Type[] A, int n)**
     - return an array of size n such that the first k elements of their array are copied from a, where k = min(n,A.length) e.g. int[] copy = Arrays.copyOf(org, 5);
     - if n > A.length, then the last n - A.length element in this array will be padded with default values, 0 for an array of int and null for array of objects
- **Arrays.copyOfRange(A,s,t)**
     returns an array of size t - s such that the elements of this array are copied in order from A[s] to A[t-1], where s < t, padded as with copy() if t > A.length
- **Arrays.equals(A,B)**
    - return true if A and B have the same number of elements and every corresponding pair of elements in the two arrays are equal. A and B have the same values in the same order
- **Arrays.fill(A, 0)**
    - store x in every cell of array A, provided the type of array A is defined so that it is allowed to store the value x
- **Arrays.sort(A)**
    - sort the array based on a natural ordering of its elements, which must be comparable
- **Arrays.sort(array, new Comparator<int[]>(){       
            public int compare(int[] a1, int[] a2) {      
                Integer.compare(a1[0], a2[0])   
             }});**       
- **Arrays.sort(arrays, (a, b) -> a.length() - b.length());**         
- **Collections.sort(list,new Comparator<String>(){            
            public int compare(String s1,String s2){           
                // Write your logic here.          
            }});**             
- **Using Java 8(lambda expression): list.sort((s1, s2) -> s1.age - s2.age);**           
- **Arrays.toString(A)**          
    - (System.out.print(Arrays.toString(arr)))
    -  return a String representation of the array A, beginning with [, ending with ], and with elements of A displayed separated by string ", “.
- **Arrays.deepToString(A)**          
    - (System.out.print(Arrays.deepToString(arr)))
    -  return a String representation of a two dimensional array A, beginning with [, ending with ], and with elements of A displayed separated by string ", “.
- **String.valueOf(A[i])**: the string representation of element A[i]
    - returns the string “null” for null reference and otherwise calls a[i].toString
- **ArrayList A[Enum]**     


## String     
String is an immutable data structure.
Each assignment and concatenation operation will result in allocation for new String 
It supports location, substring, comparing operation.

## Properties            
If we know that the charset is rather small, we can replace the Map with an integer array as direct access table.             
Commonly used tables are:            
int[26] for Letters 'a' - 'z' or 'A' - 'Z'            
int[128] for ASCII            
int[256] for Extended ASCII            

### Java library   
- **length**: String: s.length() (StringBuilder: s.length(), StringBuffer: s.length())     
static utility methods:        
String.charAt(i)         
String1.compareTo(String2) < 0 if String1 is smaller than String 2 in lexicographical order     
for integers, we use Integer1.compare(Integer2)       
String.concat(str) return a new string not updating invoking string         
String.contains(str)       
String.indexOf(str) 
String.indexOf(char) 
String.indexOf(str, offset)
String.indexOf(char, offset)    
String.lastIndexOf(str)
String.length()
String.replace(char a, char b) 
String.replace(str, str)
String.split(str)
String.startsWith(str)
String.startsWith(char)
String.endWith("str") 
str.strip()        
String.substring(start)
str.substring(start, end) the substring of s.charAt(start) to s.charAt(end - 1)  
String.toCharArray()
String.toLowerCase()    
str.split()    
> String[] str = s.split(" |-|\t|\\.");// regex |or " |-|\\(|\\) "    
String[] str = s.split("\\W");//regex "\W" matches any non-word character.     
String[] words=s.split("\\s");//splits the string based on whitespace         
 
_**transform char array to String**_      
String.valueOf(charArray)     
_**transform String to charArray**_    
char[] s = str.toCharArray()    
_String.format("%d:%02d",h,m)    

**StringBuiler**      
> convert StringBuilder into String: sb.toString()        
clear or empty a current StringBuilder: sb.setLength(0) or sb.delete(0, sb.length())      
Allocate a new one with new StringBuilder() instead of clearing the buffer: sb = new StringBuilder()     
reverse a StringBuilder: sb.reverse()  
StringBuilder.append()
StringBuilder.charAt()
StringBuilder.delete()
StringBuilder.deleteCharAt(i) delete ith letter (problem 60)                        
StringBuilder.insert()
StringBuilder.replace()
StringBuilder.toString()       
