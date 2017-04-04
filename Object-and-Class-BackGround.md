### Primitive types (basic way of storing data)
boolean: true or false 
char: 16-bit Unicode character      
byte: 8-bit signed two's complement integer      
short: 16-bit signed two's complement integer        
int: 32-bit signed two's complement integer     
long: 64-bit signed two's complement integer      
float: 32-bit floating-point number (IEEE 754-1985)             
double: 64-bit floating-point number (IEEE 754-1985)       

### range of each type
**int range**:       
**short range**:    
**long range**:    
**float range**:     
**double range**:       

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

    
