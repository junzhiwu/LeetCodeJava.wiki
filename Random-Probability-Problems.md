**[Rervoir Sampling](http://www.echojb.com/computer/2017/02/22/330179.html)**            
k = 1, 在 1 - n 中生成一个0～1之间的随机数，若 <1/k，则返回第k个，否则返回上一步留下的那个(not replace)         
```
                  上一步选中这步新的数没有被选中       
     seq.         1.. n - 1每个选中替换的概率.           n 选中并替换旧数概率   
      1                 0                                    1
      2                 1/2                                 1/2
      3          1/2 *（1 - 1/3) = 1/3                       1/3
  n = m+1        1/m * (1 - 1/(m + 1)) = 1/(m + 1)          1/(m + 1)    
```
k = n, 在 1- n 中生成一个0～1(n)之间的随机数,若小于k/n(k)，替换池中任意一个为第n个数。大于k/n,继续保留前面的数(直到数据流结束)         
```
            上一步留下的概率*(1 - 这一步不能留下的概率（即上一步留下这一步被选中替换））
                 前k个元素留下的概率均为                  第k+1个元素留下的概率为
n <= k：         此时每个元素留下的概率均为1。                            
n = k + 1，  k/k * (1 - k/(k+1) * 1/k) = k/(k+1)      k/(k+1)               
n = m + 1，  k/m * (1 - k/(m+1) * 1/k) = k/(m+1)      k/(m+1)   （可能和池中k个元素中任何一个替换）
```       
### check test case      
```  
There are 7 test cases. The answer is YES for the last three test cases (they do judge by the statistics) and NO for the first four.

One thing interesting is that no matter how wrong you are with your sampling algorithm, the code can always pass test cases #1-#4. It is because the first four cases only test if the value you return is in the given list. e.g.:

Test 1:
["Solution","getRandom"]
[[[1,2,3]],[]]

If your solution returns 1, 2 or 3, then you are good. To be specific, there is equal probability you'll return any one of these three. But the test case only call getRandom once so it might get any one of them. However, if your code returns -1 then there is no need to run the rest of the test cases.

The last three test cases call getRandom many many times. Test #4 calls getRandom 5000 times on [10,1,10,20,100]

So it is quite clear the statistics should look like this:
1 -> ~1000 times
10 -> ~2000 times
20 -> ~1000 times
100 -> ~1000 times

There must be a threshold for deviation, and it is totally possible that your correct code generate a result that is out of boundary (shit happens :o), but the probability of that happening might be even smaller than you get a job offer without Leetcode :)           
```
### 398. Random Pick Index       
_input_: Given an array of integers with possible duplicates,            
_output_: randomly output the index of a given target number.       
_assumptions_: the given target number must exist in the array.       
_constraints_: The array size can be very large. Solution that uses too much extra space will not pass the judge.                   
_essence_: pick once for reservoir with value of target           
**method 1**: pool size k = 1, n is the count of target value [count]         
since the distribution of index of target value is unknown         
randomly select an int x from 0 to count - 1,         
if x = 0, replace result with the current target index, (k = 1, prb < 1 / n, replace the index)     
```
int result = -1, count = 0;
for int i = 0 up to len - 1
   if (nums[i] == target && rand.nextInt(++count) == 0) result = i
```        
else no change, the probability is always 1/i for the ith appeared number = target         

### 382. Linked List Random Node        
_input_: a singly linked list                 
_output_: a random node's value from the linked list.            
_constraint_: Each node must have the same probability of being chosen.          
**method 1**: iterate the list two times                         
get the list's length, get a random index in [0, Random.nextInt(len)]          
iterate the list until the position of the index and return the value
_follow up_:         
What if the linked list is extremely large and its length is unknown to you?          
Could you solve this efficiently without using extra space?         
**method 2**: iterate the list one-time using reservoir sampling                         
randomly select an int x from 0 to size - 1,         
if x = 0/i, replace result with the current node value, (k = 1/i, prb < 1 / n, replace the index)     

### Random pick a number between a and b, given a random generator between 0 and 1          
_input_: number a and b, generator that can produce 0 and 1 with equal probability         
_output_: a number between a and b, inclusively         
_constraint_: all numbers in [a, b] are equally likely        
**method**: generate random number between [a, b] => generate random number between [0, b-a] + a  => use[0, 1] generate a random number between [0, b-a] => use 0, 1 to concatenate number => if 2^(i-1) < b - a <= 2^i, randomly generate i + 1 numbers, check the catenated binary number is in [0, b-a] ? return a + number : try again               
```
int OutComeNum = b - a      // 9
do {
  result = 0
  for (i = 0; (1 << i) < OutComeNum; i++) //i = 4 1001 (✔️), 1100 (✘)
       result = (result << 1) | zeroOneRandom();
} while (result > OutComeNum);
``` 
analysis:           
the probability we success on a try: 1 - (b - a) / (2 ^ i) < 1 - 2^(i-1) / (2 ^ i) = 1/2           
successive tries are independent, the probability that > k tries are needed is  <= 1/(2^k)        
the expected number of tries is <= 1 + 2(1/2)^1 + 3(1/2)^2 + ...  = 1 + 1 + 3/4 + 4/8 + 5/16 converges O(1)        
each time we generate log(b - a + 1) bits, assuming the 0/1-valued random number generator takes O(1) time       
the time complexity is O(lg(b-a+1))       
