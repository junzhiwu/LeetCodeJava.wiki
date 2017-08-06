### Concepts       
type: a classification of data with a specific scope of value and performed operations               
width of type: the number of bits of storage a corresponding variable takes in memory        
Under Java, the ranges of the integer types do not depend on the machine on which Java code is running.     
##L/l: Long integer number, 0x/0X##: Hexadecimal numbers, 0##: Octal numbers, 0b/0B##:binary number (>= Java SE7)       
Starting with Java SE 7, you can add underscores to number literals, such as 1_000_000 (or 0b1111_0100_0010) to denote one million. The underscores are for human eyes only. The Java compiler simply removes them.      
```
type       size             range                   signedness     properties     operators    
byte	  1 byte        −2^7 to 2^7 - 1
short	  2 bytes       −2^15 to 2^15 - 1
int	  4 bytes       −2^31 to 2^31 - 1
long	  8 bytes	−2^63 to 2^63 - 1
float     4 bytes       -3.4e−038 to 3.4e+038 
double    8 bytes       -1.7e−308 to 1.7e+308       Double.POSITIVE_INFINITY, Double.NEGATIVE_INFINITY
char      2 bytes       ‘u0000’(0) to ‘uffff’(65,535)              char stores Unicode character sets
boolean   4 bytes        true or false        
```
[boolean values are manipulated as 32-bit entities, but arrays of booleans use 1 byte per element.](http://stackoverflow.com/questions/1907318/why-is-javas-boolean-primitive-size-not-defined)       

**Difference between box-types and primitive types**         
An instance of a primitive class holds the actual value of the instance, but an instance of a wrapper class holds a reference to the object. i.e. The address of the place where the object would be found.         
  
**The role of auto-boxing**     
Autoboxing is the automatic conversion that the Java compiler makes between the primitive types and their corresponding object wrapper classes.       
**The Java compiler applies autoboxing when a primitive value is:**       
Passed as a parameter to a method that expects an object of the corresponding wrapper class.      
Assigned to a variable of the corresponding wrapper class.       
**Prefer the box-type static methods for comparing values**          
Double.compare(x,1.23) instead of x == 1.23 -- more resilent to floating point value like infinity, NAN
   
**limit of auto-boxing**       
why [Character](https://docs.oracle.com/javase/tutorial/java/data/characters.html)[] c = new char[]{'a', 'b'} will [not compile](https://stackoverflow.com/questions/24823420/what-is-the-difference-between-char-and-character-in-java)  

All of the java.lang package wrapper classes are [**immutable**](http://www.javaranch.com/journal/2003/04/immutable.htm): Boolean, Byte, Character, Double, Float, Integer, Long, Short, String.
     
```
List<Integer> li = new ArrayList<>();
for (int i = 1; i < 50; i += 2)
    li.add(i);
Although you add the int values as primitive types, rather than Integer objects, to li, the code compiles. Because li is a list of Integer objects, not a list of int values, you may wonder why the Java compiler does not issue a compile-time error. The compiler does not generate an error because it creates an Integer object from i and adds the object to li. Thus, the compiler converts the previous code to the following at runtime:

List<Integer> li = new ArrayList<>();
for (int i = 1; i < 50; i += 2)
    li.add(Integer.valueOf(i));
```
[ Integer Pool ](http://www.devx.com/tips/Tip/42276)       

**Java methods (library)**         
_utility methods for primitive types in [Math](https://docs.oracle.com/javase/7/docs/api/java/lang/Math.html)_         
return double: floor(a), ceil(b), pow(a, b), sqrt(a), log(a), log10(a), log1p(a) //log(a + 1)           
return the type of intput: min(a,b), max(a,b), abs(a)             
round(double) -> long, round(float) -> int          
      
**_factories_**        
valueOf(String s) − This returns an object holding the value of the specified string representation.     
Float a = Float.valueOf("80");    
Double.valueOf("1.23")      
Boolean.valueOf(true)  
Integer.valueOf(5) //returns an Integer object holding the value of the specified primitive.     
valueOf(String s, int radix) − This returns an Integer object holding the integer value of the specified string representation, parsed with the value of radix.
Integer b = Integer.valueOf("444",16);     
**_interconvert integers, character and string_**       
character -> integer: Character.getNumericValue(x)//x - '0'        
integer -> character: (char)(3 + '0') 
integer -> string:  [String.valueOf](https://stackoverflow.com/questions/3335737/integer-tostringint-i-vs-string-valueofint-i)(123)      
string -> integer: Integer.parseInt("42")   
float -> string: Float.toString(-1.23)        
_Random library in java_          
nextInt(16)        
nextBoolean()   
nextDouble()       

**techniques for solving problems:**       
bitwise operators      
**_the fast way of clear/set/get the lowermost set bit_**:             
get the lowest bit that is 1: y = x & ~(x - 1)       
remove the lowest bit that is 1: x ^ (x & ~(x - 1)) = x & (x - 1)      
check odd or even: count all number than check count % 2 == 1 or count ^= 1 each time (count = 0 initially)       

**perform a large number of computations**:         
_**process multiple bits at a time**_ and _**cache result in an array based lookup table**_.  
use masks and create them in a machine independent way       
use a cache to accelerate operations by using it to brute force small inputs    
commutativity and associativity can be used to perform operations in parallel and reorder operations    

### [Regression Expression Pattern](https://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html)           
'+'  one or more        
'*' zero or more          
[a-z] range       
| or          