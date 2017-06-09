### 398. Random Pick Index       
_input_: Given an array of integers with possible duplicates,            
_output_: randomly output the index of a given target number.       
_assumptions_: the given target number must exist in the array.       
_constraints_: The array size can be very large. Solution that uses too much extra space will not pass the judge.                   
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
k = n, 在 1- n 中生成一个0～1之间的随机数，若小于k/n，替换池中任意一个为第n个数。大于k/n，继续保留前面的数(直到数据流结束)返回此k个                
```
            上一步留下的概率乘以(1 - 这一步不能留下的概率（即上一步留下这一步被选中替换））
                 前k个元素留下的概率均为                  第k+1个元素留下的概率为
n <= k：         此时每个元素留下的概率均为1。                            
n = k + 1，  k/k * (1 - k/(k+1) * 1/k) = k/(k+1)      k/(k+1)               
n = m + 1，  k/m * (1 - k/(m+1) * 1/k) = k/(m+1)      k/(m+1)   （可能和池中k个元素中任何一个替换）
那么，当 n = m+1 时，第m+1个元素留下的概率为1/(m+1)，前m个元素留下的概率均为：k/m * (1 - k/(m+1) * 1/k) = k/(m+1)，其中：k/m为上一步留下来的概率，k/(m+1) * 1/k 为这一步不能留下来的概率（第m+1个留下来，同时池中一个元素被踢出的概率）。
综上可知，算法成立。        
```
