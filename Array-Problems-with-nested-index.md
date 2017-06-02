### 565. Array Nesting          
_input_: A zero-indexed array A consisting of N different integers is given.        
_output_:  the size of the largest set S[K] for this array.        
_assumption_:        
1 The array contains all integers in the range [0, N - 1].      
2 Sets S[K] for 0 <= K < N are defined as follows: S[K] = { A[K], A[A[K]], A[A[A[K]]], ... }.         
3 Sets S[K] are finite for each K and should NOT contain duplicates.        
**essence**: treat the array as a linked list, the ith number's next index is the nums[i]       
**method 1**: iterate the array with a set O(n) time and O(n) space                
each time add the number into the set until met a duplicate and update the current size if it's larger         
**method 2**: iterate the array and label the visited value as 1 O(n) time and O(1) space       
each time set nums[i] as -1, only iterate the loop with number of value >= 0, update the larger size         
      
