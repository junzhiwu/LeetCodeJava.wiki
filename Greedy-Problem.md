## Greedy Problem            
### 55. Jump Game         
_input_: an array of non-negative integers,         
_output_: Determine if you are able to reach the last index.           
_assumption_:           
You are initially positioned at the first index of the array.        
Each element in the array represents your maximum jump length at that position.          
**essence**: reach the farthest position we can reach                 
**method 1**: O(n) time and O(1) space                    
iterate the steps, each time update the farthest position we can reach             
if we already pass the farthest position, we cannot go to the next step, return false          
**method 2**: track the farthest position each time it can reach                   
if it already reaches the farthest position and the farthest position < lastIndex return false          
if the possible farthest position is already >= the last index, true           
otherwise, keep going until we met one of the above situations         
**method 3**: walk backward from the last index.           
Keep track of the smallest index that can "jump" to the last index.             
Check whether the current index can jump to this smallest index.           

### 121. Best Time to Buy and Sell Stock     
input: integer array, each element is a price of each date     
output: the maximum profit       
assumption and constraints: If you were only permitted to complete **at most one transaction** (ie, buy one and sell one share of the stock), design an algorithm to find the maximum profit.            
corner case: the array has <= 1 item, we have no profit, return 0
essence: we need to get the minimum buy price for each date, then get the maximum profit
method 1: 1 brute force, for each buy price, try the profit and update the max       
method 2: find the maximum subarray of price difference - divide and conquer       
T(n) = 2T(n/2) + Θ(n) = θ(nlogn)
```
base case: low = high, return (low, high, A[low])
recursive case:
divide: mid = (low + high)/2      
conquer: (left-start, left-end, left-sum) = f(A, low, mid)      ---1 in left subarray (smaller instance OrgPro)       
         (right-start, right-end, right-sum)=f(A, mid + 1, high) --2 in right subarray        
combine: (mid-start, mid-end, mid-sum) = g(A, low, mid, high)   ---3 across the mid point (not < Orgin Problem)     
                update the left/right boundary index and max continuous sum (from mid point to left/right)   
                left: 0 - mid, right = mid + 1 - high
         compare left-sum, right-sum and mid-sum, return (start, end, sum) for the part with the largest sum (>=)       
```
method 3: two pass, use an array to store the minimum buy price for each date O(n) time and O(n) space    
method 4: one pass, O(n) time and O(1) space     
iterate the array, each time update the minimum buy price and the maximum profit so far       

### 122. Best Time to Buy and Sell Stock II   
input: integer array, each element is a price of each date     
output: the maximum profit    
assumption and constraints: You may complete **as many transactions as you like** (ie, buy one and sell one share of the stock multiple times). However, you may not engage in multiple transactions at the same time (ie, you must sell the stock before you buy again).        
corner case: the array has <= 1 item, we have no profit, return 0          
essence: we accumulate the profit as we met a peak or the end of the array
method 1: O(n) time and O(n) space         
iterate the array, store the current maxSellPrice and minBuyPrice      
if find a higher price, update the maxSellprice      
if find the number right to a peak of price (or end of the array), accumulate the profit and update the next minBuyPrice

### 406. Queue Reconstruction by Height   
input: 2d array: pairs of integers (h, k), h is the height of the person and k is the number of people in front of this person who have a height greater than or equal to h     
output: the 2-dimensional array after sorting
method 1: O(n) time and O(n) space         
sort the array, as height in decreasing order and k in increasing order     
for each array in the array of array, add the array into list at index array[1]     
list <-> array, Arrays.sort(), priorityQueue<>(comparator)     
method 2: 

### 452 Minimum Number of Arrows to Burst Ballons
input: 2d array: points of ballon's left and right end   
output: the smallest number of arrows to burst all ballons
method 1: O(nlgn) time and O(1) space         
将终点排序，从第二个开始向后看，每次遇到没有重叠的区域，需要增加一支箭, 同时更新终点为新的区域的终点           
将起点排序，从倒数第二个开始向前看，每次遇到没有重叠的区域，需要增加一支箭, 同时更新起点为新的区域的起点          
将终点排序，从第二个开始，每次遇到有重叠的区域更新终点（可射区域的最大值）为两区域最小的终点, 如果遇到没有重叠的区域，需要增加一支箭, 同时更新终点为新的区域的终点         
将起点排序，从倒数第二个开始，每次遇到有重叠的区域更新起点（可射区域的最小起点值）为两区域最大的起点，如果遇到没有重叠的区域，需要增加一支箭, 同时更新起点为新的区域的起点       

### 253. Meeting Rooms II      
_input_:  an array of array [si, ei] start and end time of meetings                  
_output_: the minimum number of conference rooms required.                          
_corner case:_ null input or len == 0 —> return 0               
_assumption and constraint_: si <= ei         
_essence_: count the intersections of the intervals and the maximum number of intervals in different intersections                  
**method 1**: check if all two array that ej > si or sj < ei, if not return false O(n^2) time and O(1) space                


### 630. Course Schedule III         


