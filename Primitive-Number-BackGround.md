### Primitive types
boolean, byte, int, short, long, float, double 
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

    
