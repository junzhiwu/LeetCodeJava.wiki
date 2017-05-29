### 164. Maximum Gap      
**method 1** use definition: sort the array and find the max consecutive absolute difference        
O(nlogn) time and O(1) space    
**method 2**: bucket sort         
find the max and min of the array, get the average bucket size: (max - min)/len - 1,        
new array bucketMin and bucketMax, iterate the numbers and update min and max for each bucket the number in      
iterate the range min-bucketMin[0],bucketMax[0]-bucketMin[1],...bucketMax[len - 2]-max, update the maxGap               
**method 3**: radix sort with radix of 2  O(n) time and O(n) space           
**method 4**: radix sort with radix of 10 O(n) time and O(n) space        
1 find the maximum value in nums array as the threshold to end while loop.
2 (nums[i] / powerOfTen) % 10 is used to get the digit, for each digit, its value serves as the index to
access the count array, which stores the index to access the numbers after sorting in sorted array.
3 calculate the maximum gap from the sorted array       
**method 5**: radix sort using treeMap to save list of numbers in a bucket (corresponds to a key value)        
