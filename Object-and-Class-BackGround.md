Every **object** is an instance of a **class**, which serves the type of the object and as a blueprint, defining the data which the object stores and the methods for accessing and modifying that data.     
> **Member field** (instance variables): associated with an object of a class, must have a type (primitive or class type)            
**Member method**: blocks of code that perform actions on the data     
**accessor**: a method that returns information to the caller without changing any instance variables       
**update**:  a method that may change one or many instance variables when called.

### Primitive types (basic way of storing data)
> boolean: true or false 
char: 16-bit Unicode character      
byte: 8-bit signed two's complement integer      
short: 16-bit signed two's complement integer        
int: 32-bit signed two's complement integer     
long: 64-bit signed two's complement integer      
float: 32-bit floating-point number (IEEE 754-1985)             
double: 64-bit floating-point number (IEEE 754-1985)       

### range of each type
> **int range**:       
**short range**:    
**long range**:    
**float range**:     
**double range**:   

**Classes** are known as **reference types** in Java, of that type is known as a **reference variable**.     
A reference variable stores the location (i.e., memory address) of an object from the declared class, it can also store a special value, null, which means lack of an object.
 
A new object is created by using the **new** operator followed by a call to a constructor for the desired class. A constructor is a method that always shares the same name as its class. The **new** operator returns a reference to the newly created instance; the returned reference is typically assigned to a variable for further use.
The dot operator provides the access to the member of the class for an instance of the class (object). 

### Wrapper Type:     
Many data structure and algorithm in Java's libraries that are specifically designed so that they only work with object types (not primitives). To deal with this, Java defines a **wrapper class** for each base type.   

Java provides additional support for implicitly converting between base types and their wrapper types through a process known as **automatic boxing and unboxing**. 
> Base Type    Class Name    Creation example            Access Example            
   boolean      Boolean     obj = new Boolean(true)     obj.booleanValue()     
   char        Character    obj = new Character('a')    obj.charValue()     
   byte           Byte      obj = new Byte((byte)1)     obj.byteValue()     
   short         Short      obj = new Short((short)2)   obj.shortValue()    
   int          Integer     obj = new Integer(12)       obj.intValue()     
   long         Long        obj = new Long(1024L)       obj.longValue()    
   float        Float       obj = new Float(3.14F)       obj.floatValue()    
   double       Double      obj = new Double(3.14)       obj.doubleValue()     

### inversion between integer numbers

### inversion of numbers in different radix

### box type


### PseudoRandom Number Generation    
**generate next number**:      
next = (a * cur + b) % n, n = 2^48    
next number is determined by the previous number, the place to start is seed    
**methods in java.util.Random class **
setSeed(s) set the seed of this pesudorandom number generator to the long s   
nextInt(): return the next pesudorandom int value        
nextInt(n): return the next pseudorandom int value in the range from 0 up to but not including n   
nextDouble(): return the next pseduorandom double value, between 0.0 and 1.0    
nextBoolean(): return the next pseudorandom boolean value     

    
