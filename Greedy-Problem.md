## Greedy Problem

### 121. Best Time to Buy and Sell Stock     
input: integer array, each element is a price of each date     
output: the maximum profit    
corner case: the array has <= 1 item, we have no profit, return 0
essence: we need to get the minimum buy price for each date, then get the maximum profit
method 1: 1 brute force, for each buy price, try the profit and update the max      
method 2: two pass, use an array to store the minimum buy price for each date O(n) time and O(n) space    
method 3: one pass, O(n) time and O(1) space     
iterate the array, each time update the minimum buy price and the maximum profit so far     

### 122. Best Time to Buy and Sell Stock II   
input: integer array, each element is a price of each date     
output: the maximum profit    
corner case: the array has <= 1 item, we have no profit, return 0
essence: we accumulate the profit as we met a peak or the end of the array
method 1: O(n) time and O(n) space         
iterate the array, store the current maxSellPrice and minBuyPrice      
if find a higher price, update the maxSellprice      
if find the number right to a peak of price (or end of the array), accumulate the profit and update the next minBuyPrice