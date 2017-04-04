Every **object** is an instance of a **class**, which serves the type of the object and as a blueprint, defining the data which the object stores and the methods for accessing and modifying that data.     
> **Member field** (instance variables): associated with an object of a class, each instance variable must have a type (primitive or class type)            
**Member method**: blocks of code that perform actions on the data     
**accessor**: a method that returns information to the caller without changing any instance variables       
**update**:  a method that may change one or many instance variables when called.    
**method's signature**: a method name combined with the number and types of its parameter, which determine the actual method to perform a certain call if there are several methods with the same name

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

all of the wrapper types provide support for converting back and forth between string literals
>Integer b = new Integer("-135");
int n = Integer.parseInt("2013");

### Class Type     
> **Classes** are known as **reference types** in Java, of that type is known as a **reference variable**.     
A reference variable stores the location (i.e., memory address) of an object from the declared class, it can also store a special value, null, which means lack of an object.

### this keyword    
**this** keyword is automatically defined a reference to the instance upon which the method was invoked.   
3 common uses:    
> To store the reference in a variable, or send it as a parameter to another method that expects an instance of that type as an argument    
To differentiate between an instance variable and a local variable with the same name    
To allow one constructor body to invoke another constructor body
### Operators  
**New Operator and Dot Operator**
> A new object is created by using the **new** operator followed by a call to a constructor for the desired class. A constructor is a method that always shares the same name as its class. The **new** operator returns a reference to the newly created instance; the returned reference is typically assigned to a variable for further use.
The dot operator provides the access to the member of the class for an instance of the class (object). 

**Increment and Decrement Operator**     
> if the operator is used in front of a variable reference, then the variable is first incremented or decremented by 1 before its value is read into the expression     
if the operator is used after a variable reference, then the vriable is first read and then the variable is incremented or decremented by 1.

**Logical Operator**
> The and and or operators short circuit, in that they do not evaluate the second operand if the result can be determined based on the value of the first operand       

**Casting** 
> Casting is an operation that allows us to change the type of a value.    
explicit casting: (type) exp, type is the type that we would like the expression exp to have.    
The syntax may only be used to cast from primitve to primitve type, ofr from reference to reference type 
implicit casting: based upon the context of expression     
we can perform a widening cast between primitive types without explicit use of the casting operator.
narrow casting will results in compiler error. 
### inversion between integer numbers

### inversion of numbers in different radix

### Access Control Modifiers     
>keywords known as **modifiers** can be placed to convey additional stipulations about that definition.     
**Access Control Modifiers** control the level of access (also known as visibility) that the defining class grants to other classes in the context of a larger Java program.  
The ability to limit access among classes supports a key principle of object-orientation known as encapsulation
* The **public** class modifier designates that all classes may access the defined aspect   
* The **protected** class modifier designate that access to the defined aspect is only granted to classes that are designated as subclasses of the given class through inheritance or in the same package.   
* The **private** class modifier designate that access to a defined member of a class be granted only to code within that class  
* If no explicit access control modifier is given, the defined aspect has a **package-private access level**. This allows other classes in the same package to have access, but not any classes or subclasses from other packages.    

### **The static Modifier**    
The static modifier in Java can be declared for any variable or method of a class.     
> When a variable of a class is declared as static, its value is associated with the class as a whole, rather than with each individual instance of that class.        
Static variables are used to store “global” information about a class.    
Static variables exist even if no instance of their class exists.

>When a method of a class is declared as static, the method is not invoked on a particular instance of the class using the traditional dot notation. Instead, it is typically invoked using the name of the class as a qualifier.
To use a static method, you do not need to create an instance of the class; the method is called using a syntax with the class name as the qualifier before the dot operator.
Static methods can be useful for providing utility behaviors related to a class that need not rely on the state of any particular instance of that class.

### **The abstract Modifier**         
> A method of a class may be declared as abstract, in which case its signature is provided but without an implementation of the method body. Abstract methods are an advanced feature of object-oriented programming to be combined with inheritance.    
* Any subclass of a class with abstract meth- ods is expected to provide a concrete implementation for each abstract method.    
* A class with one or more abstract methods must also be formally declared as abstract, because it is essentially incomplete. (It is also permissible to declare a class as abstract even if it does not contain any abstract methods.)    
* Java will not allow any instances of an abstract class to be constructed, although reference variables may be declared with an abstract type.    

### **The final Modifier**
> A variable that is declared with the final modifier can be initialized as part of that declaration, but can never again be assigned a new value.     
* If a primitive variable is final, then it is a constant.  
* If a reference variable is final, then it will always refer to the same object (even if that object changes its internal state).   
* If a member variable of a class is declared as final, it will typically be declared as static as well, because it would be unnecessarily wasteful to have every instance store the identical value when that value can be shared by the entire class.
> Designating a method or an entire class as final has a completely different consequence, only relevant in the context of inheritance. A final method cannot be overridden by a subclass, and a final class cannot even be subclassed.


### Parameters    
All parameters in Java are **passed by value**: any time we pass a parameter to a method, a copy of that paramete made for use within the method body. 
>if we pass an int variable to a method, then integer value is copied. The method can change the copy, but not the original.  
if we pass an object reference as a parameter to a method, then the reference is copied as well.
### PseudoRandom Number Generation    
**generate next number**:      
next = (a * cur + b) % n, n = 2^48    
next number is determined by the previous number, the place to start is seed    
**methods in java.util.Random class**
> setSeed(s) set the seed of this pesudorandom number generator to the long s   
nextInt(): return the next pesudorandom int value        
nextInt(n): return the next pseudorandom int value in the range from 0 up to but not including n   
nextDouble(): return the next pseduorandom double value, between 0.0 and 1.0    
nextBoolean(): return the next pseudorandom boolean value     

    
