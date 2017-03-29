### background knowledge        
Boyer-Moore Majority Vote algorithm,(http://goo.gl/64Nams)        

### P169. Majority Element   
_input_: an integer array of size n     
_output_: the majority element that appears more than ⌊ n/2 ⌋ times.      
_corner case_: the array is null (return 0) or the length <= 2 (return the length)          
**method 1**: sort the array and return the middle element O(nlogn) time  and O(1) space    
if the element appears more than n/2 times, the middle element must be the majority element         
**method 2**: use hashMap to count each number and return if its count > n/2  O(n) time and O(m) space    
**method 3**: Linear Time Majority Vote Algorithm O(n) time and O(1) space     
iterate the number 1)if count = 0, set it as majority element and increment count by 1      
3)if the count is positive and the number is (not) the set majority element, increment (decrement) count by 1   
**method 4**: Randomization: O(n) - O(n^2) time and O(1) space     
randomly pick an element and see if it is the majority one (probability is higher)        
**method 5**: Bit manipulation: O(n) time and O(1) space           
get the count of each bit appears for all the numbers into a "bitmap"     
reconstruct the majority number using bits appear > len/2 times        
