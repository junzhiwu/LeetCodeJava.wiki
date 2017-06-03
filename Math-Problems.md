### LeetCode 66 Plus One        
_input_: a non-empty array of digits         
_outpu_: plus one to the integer.         
_assumption and constraints_:        
The integer do not contain any leading zero, except the number 0 itself.         
The digits are stored such that the most significant digit is at the head of the list.               
_essence_: from the LSB to MSB, if digit < 9, plus 1 and return, if digit = 9, change it to 0 (repeat until MSB)         
if not return, return new array of length + 1, with the MSB of 1
**method 1**: in java, element has default value of 0, just set the first number in the new array as 1 and return            
_follow up_: if the input is an ArrayList, we just plus the last digit by 1         
iterate the list from right to left(2nd), if the current digit is 10, set it as 0, and add 1 to the previous digit           
check the first digit, if it is 10 set it as 0 and add 1 to 0th position       
return list      

### LeetCode 204. Count Primes
_input_: a non-negative number               
_output_: the number of prime numbers less than n.        
_essence_: check prime    
**method 1**: check 1 - n-1 whether the number is prime: O(nlogn) time and O(1) space                
for (i = 2 to sqrt(n)) if n % i == 0 return false, return true;         
improve by removing the even number(false) except 2 (true)         
**method 2**: for each prime, we eliminate all its multiples  O(n) time and O(n) space             
use a boolean array notPrime, from 2 to n, if notPrime[i] is false, ++count and set all multiples of i to true           
**method 3**: for each odd prime i, we decrease n / 2 by the count of all multiples i * i + even * i < n         
improve method 2: O(n) time and O(1) space, O((n - 3) / 2)           
i. all even numbers except 2 are not prime, we initiate count as n / 2,        
ii. Starting with an odd prime-candidate above 2 (3), increment by to skip evens (which we know are not prime)
iii. i * i is composite, i * i + i is still composite since it has common factor of i,          
iv. i is a odd, i * i + odd * i = even, which is already removed, so we just consider i * i + even * i          
 
### LeetCode 223 Rectangle Area          
_input_: coordinates of bottom left corner(A, B)/(C, D) and top right corner(E, F)/(G, H) of two rectangles          
_output_: the total area covered by two rectilinear rectangles in a 2D plane.              
_assumption and constraints_: total area is never beyond the maximum possible value of int.         
_corner case_: the difference between two coordinate may be beyond the maximum        
_essence_: get the overlapped area    
**method 1**: check if two rectangles are intersected if so, calculate the overlap area        
areaNoOverlap = (D - B)*(C - A) + (H - F) * (G - E)       
if intersected (A <= G and C >= E) AND (B <= H and D >= F)
areaOverlap = (min(C, G) - max(A, E)) * (min(D, H) - max(B, F))     
**method 2**: no check, calculate the potential overlap area      
overLap: left = max(A, E), right = max(left, min(C, E)) (if right = left, no intersection)        
         bottom = max(B, H), top = max(bottom, min(D, F)) (if bottom = top, no intersection)         

### 492. Construct the Rectangle       
_input_:  a specific rectangular web page’s area          
_output_: the length L and width W of the rectangular web page (array of size 2)                    
_constraints_:            
1. The area of the rectangular web page you designed must equal to the given target area. 
2. The width W should not be larger than the length L, which means L >= W.
3. The difference between length L and width W should be as small as possible.

_assumption_ : 
1. The given area won't exceed 10,000,000 and is a positive integer
2. The web page's width and length you designed must be positive integers.

_essence_: find two closest factors l and w whose product is the input area, l > w     
**method 1**: w < sqrt(area), iterate w from 1 to sqrt(area), update l and w  O(log n) time and O(1) space        
l = area / w, if l * w = area and l - w < minDiff (intial value is area)              
**method 2**: w decrease from (int) sqrt(area) until l = area / w satisfies that l * w = area           

