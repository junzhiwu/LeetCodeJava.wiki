> recursion is the key in the backtracking programming: we backtrack to find the solution        
```
pick a starting point        
while (problem is not solved)    
     for each path from the starting point 
         if the selected path is safe 
            select it and make recursive call to rest of the problem           
            if recursive calls return true, return true
            else undo the current move 
     if none of the move works out, return false
```
**note**: to undo the last move,        
if we add an element in a list, we need to remove that element (list.size() - 1)           
if we add an element in an array, we can change value at that position in next iteration (loop）        
if we concatenate a letter in a string [immutable] we keep the original one before appending for next use                   
dfs in tree uses backTrack         

- [BackTracking general idea](#b1)     
- [general backtracking problems](#b2)        
- [Combination of Factors or Sum component](#b3)
- [Combination with mapping array or selection of fixed size ](#b4)
- [Combination with Partition](#b5)
<a name="b1" />    
     
## BackTracking general idea: solve the problem to find all possible valid cases       
   【brute force】: draw a tree to represent the solution space, use dfs (bfs)iteration to track all the nodes     
    ~ ending condition: check if we reach down to the leaf node     
    ~ unifying the base case is needed at sometimes (p254)    
    ~ decision region: searching method and state definition         
    ~ parameters are used to indicate current position and solution set (list)       
    ~ pruning method: set, string, sort, map    
   【recursion】: backTrack(input, result, path, pos), find the relation between nth and n+1 th level          
```
    pos: recursion index, path: tempPartialResult          
    if we need to map list, we need to create a private static final variable outside of the backTrack function               
    the primitive parameter state is not stored in recursion      
    while the state of a global variable or a reference variable is stored    
        if we need to add the current result List<mutable Object> into the result， we need to new ArrayList<mutable Object>(list) to store the state    
```

<a name="b2" />    

## general backtrack problems        
### permutation (w/o valid condition)          
backTrack(input, output, tmpResult, recIndex), sometimes change input as updating recIndex          
recIndex can be curLen, or startIndex in sorted unique candidates array (to avoid duplicate combination)         
for candidates with duplicates, we can use conditions in for loop or a boolean array to check visit state         
```
(condition) add tmpResult<Object> into result list (if Object is mutable), create a new object before adding)   
for loop to iterate possible candidates
   condition to avoid duplicate continue (use index for a sorted array or last element in tmpResult)
   condition to avoid invalid candidates break    
   tmpResult.add(new candidate)
   backTrack(input, output, tmpResult, recIndex)
   tmpResult.remove(size - 1)
```       
### P46. Permutation
_input_: int array num              
_output_: permutation list     
_assumption and constraints_: no duplicates     
_corner case_: null input -> empty list        
_essence_: build and traverse the solution tree, return the list of the leaves nodes             
**method 1**: based on the element for each position O(n*n!) time and O(n^2) space          
每次更新list,复制当前list并在不同的位置加上新数字 -> 新的list  **直到list.len = len**                  
for each list on the current level, there are (list.len + 1) possible lists on next level, each with a new element (iterated input) added at the position of from 0 to (list.len)th position in the current list.     
adding an element results in a new layer, which depends on last layer (additional space for the immediate layer)        
**method 2**: based on the position for each element O(n*n!) time and O(n) space       
每次从nums[0 ~ len-1]中选一个放在ith位置, 用list.contain()或者boolean array check 是否有重复元素 **直到list.len = len**                    
ending condition: when the temp list has the same size as the input length, we add it into result list      
for each number in the input, if it has not been added into the temp list, we add it and make a recursive call and after the recursion, we remove that number and save position for the next iterated number     
**to improve**: check if added before in list costs O(n) time      
**one improvement**: use boolean array as flag O(n) space        
**method 3**: improve method 2 by swapping the element in place  O(n*n!) time and O(n) space         
每次从nums[0 ~ len-1]中选一个放在ith位置,交换start和ith[start ~ len - 1]元素,recursion后再换回来**直到list.len = len**          
1 2 3 -> 1 **2** 3  -> 1 **3** **2**              
      -> **2** **1** 3  -> 2 **3** **1**              
      -> **3** **2** 1  -> 3 **1** **2**              
parameter: **_start_** is the position to add number, _**index**_ is the position of number currently iterated   
avoid checking duplicate: after we add a new number, we swap **_start_** with _**index**_ in the array      
**method 4**: same as method 3  O(n*n!) time and O(n) space       
直接改变input array, **直到start = len**, 把换位后的array复制到新建的临时list中，加入result         
only when the array is iterated once, we copy the swapped array nums into a temp list and add into the result       
no need to add and remove in the iteration

### P47. Permutation II
_input_: int array num              
_output_: permutation list     
_assumption and constraints_: the array has duplicates     
_corner case_: null input -> empty list        
_essence_: build and traverse the solution tree, return the list of the leaves nodes       
**method 1**: based on the element for each position O(n*n!) time and O(n^2) space          
每次更新list,复制当前list并在不同的位置加上新数字 -> 新的list  **直到list.len = len** + Set<List> result 去重                                        
for each list on the current level, there are (list.len + 1) possible lists on next level, each with a new element (iterated input) added at the position of from 0 to (list.len)th position in the current list.        
_trick_: use set<List> to avoid duplicate, set -> list new List<List<>> (result)              
**method 2**: based on the position for each element O(n*n!) time and O(n) space          
每次从**sorted** nums[0 ~ len-1]中选一个放在ith位置, 用boolean array check是否有重复元素 **直到list.len = len**                    
ending condition: when the temp list has the same size as the input length, we add it into result list      
for each number in the input, if it has **not been added into the temp list and not a duplicate,** add it and make a recursive call and after the recursion, remove that number and save position for the next iterated number       
**check if added before**: use boolean array as flag O(n) space   
**check duplicate value**: first sort the array, then use index to locate value in array        
**method 3**: use set and swapping the element in place  O(n*n!) time and O(n^2) space     
每次从nums[0 ~ len-1]中选一个放在ith位置,用set去重, 交换start和ith[start ~ len - 1]元素,recursion后再换回来**直到list.len = len**          
parameter: **_pos_** is the position to add the number, _**index**_ is the position of current number         
avoid checking added before or not: after we add a new number, we swap **_pos_** with _**index**_ in the array    
use set to check if we met a duplicate number    
**method 4**: same as method 3  O(n*n!) time and O(n^2) space     
直接改变input array, set<List>, 把unique的元素换位后复制array到新建的临时list中，加入result**直到start = len**          
查重：if (i != start && nums[i] == nums[start]) continue                  
only when the array is iterated once (start == nums.length), 复制元素新建list到result中                 
no need to add and remove in the iteration            
use set<List<Integer>> result to store lists, return new ArrayList<List<Integer>>(result)           
[267. Palindrome Permutation II](https://github.com/junzhiwu/LeetCodeJava/wiki/Anagram-and-Palindrome-Problems)

### 78. Subsets           
_input_: a set of distinct integers, nums,          
_output_: return all possible subsets.           
_Note_: The solution set must not contain duplicate subsets.           
**trick**: 每个subset 非降序， **sort nums, start**           
**method 1**: iteration, each time add a new number based on last result         
每次对所有的list加入新的元素，作为新的list加入result (keep original list)         
[] -> [] **[1]** -> [] [1] **[2] [1, 2]** -> [] [1] [2] [1, 2] **[3] [2, 3] [1, 2, 3]**           
**method 2**: recursion, each time choose a nums[i] or not choose nums[i]         
```java 
backTrack1(int[] nums, List<List<Integer>> result, int start, List<Integer> tmpResult) 
result.add(new ArrayList<Integer>(tmpResult));  //加入当前list                                             
for int i = start to nums.len                   //从start到len                                        
    tmpResult.add(nums[i])                      //select nums[i]作为当前元素
    helper(nums, result, i + 1, tmpResult);     //下一步recursion(start + 1)
    tmpResult.remove(list.size() - 1);          //删除startth元素让位给下一个iterated元素

backTrack2(int[] nums, List<List<Integer>> result, int index, List<Integer> tmpResult) 
if (index == nums.length) result.add(new ArrayList<Integer>(tmpResult));       //直到index = len 加入list                                        
tmpResult.add(nums[index]);                                                    //选择num[index]放入当前list
backTrack1(nums, result, index + 1, tmpResult); //choose indexth number        //下一步recursion(选择/跳过num[index+1])
tmpResult.remove(tmpResult.size() - 1);                                        //不想做num[index]放入当前list
backTrack1(nums, result, index + 1, tmpResult); //not choose indexth number
```        
**method 3**: use bit manipulation of radix 2       
n个digit组成一个数字0 ~ 2^n - 1, 对每个数字如果ith bit is 1, nums[i]在当前的list中         
each digit is 0 or 1, nums.len digit -> 2 ^ len states (values), each number is a subset        
we record the position of 1s of each value as a subset        
```java 
for i = 0 to 1 << len - 1//number of states 
    new List<Integer>() as subset                    //new subset, new index = 0 
    for (int j = 0 to len) //len 个 digit            //for (int j = i; j > 0; j >>= 1, index++)
        if ((i & (1 << j)) != 0) //jth digit is 1    //     if ((j & 1) == 1) 
            subset.add(nums[j])                      //         subset.add(nums[index])                          
    result.add(subset)                               
```

### 90. Subsets II               
_input_:  a collection of integers that might contain duplicates, nums,         
_output_: return all possible subsets.          
_Note_: The solution set must not contain duplicate subsets.           
**method 1**: iteration, each time add a new number based on last result (lastNum, lastSize)         
[] -> [] **[1]** -> [] [1] **[2] [1, 2]** -> [] [1] _[2] [1, 2]_ **[2, 2] [1, 2, 2]**        
if unique number: for [0 ~ newSize - 1]th list + nums[i]          
else for each list in [size ~ newSize - 1]th list + nums[i]        
=> for unique number, update lastSize = result.size(), [not updated in first iteration lastNum = nums[0]]                                
size = result.size();         
for (int i = size - lastSize; i < size; i++)          
**method 2**: recursion, each time choose a nums[i] or not choose nums[i]        
```java 
backTrack1(int[] nums, List<List<Integer>> result, int start, List<Integer> tmpResult) 
result.add(new ArrayList<Integer>(tmpResult));                                               
for int i = start to nums.len              
    //if(i > start && nums[i] == nums[i-1]) continue; // skip duplicates                                        
    tmpResult.add(nums[i])
    helper(nums, result, i + 1, tmpResult);
    tmpResult.remove(list.size() - 1);
    // while (i < len - 1 && nums[i] == nums[i + 1]) i++;
```

### 491 increasing sequences                   
cannot sort the input, 
use set to check duplicate       
add to result cannot return immediately                        


### 89 Gray Code:
_input_: int num  
_output_: the list of gray code: the continuous number differ in 1 bit      
**method1**: find the rule,    
保留前pow(2,i - 1)位,后pow(2,i - 1)位通过1 << i 与前pow(2,i - 1)位的逆序获得 （反射码）·
each time we copy the list, append (2 ^ i) + the number from reversed list     
**0**,     
**0**1,       
**1**1, **1**0        
**1**10, **1**11, **1**01, **1**00      
result.add(1 >> i + for(num: result.reverse())    
**method2**: accordingto the rule 
 Gi = ((i << 1) ^ i) >> 1 =  i ^ (i >> 1) = i ^ (i / 2) 
gray code each number from 0 to 1 << n      

### 131 Palindrome Partitioning
_input_: String s      
_output_: all possible palindrome substring List<List<String>> list     
**method 1:** backtracking      

<a name="b3" />    
     
## Combination of Factors or Sum component                   
### 77. Combinations  【杨辉三角】                      
_input_: two integers n and k           
_output_:  all possible combinations of k numbers out of 1 ... n.         
_assumption: k >= 0 and k <= n           
_essence_: 1 2 3 4   12 13 14  23 24 34              
**method 1**: backTracking with recursion          
backtrack(input, result, tempResult, start)          
to avoid duplicate, we keep start number increase in order, recIndex is tempResult.size and start       
in each combination, former number is smaller than the following number.                
```
basecase: if tempResult.size = k, add current tempResult into result and return        
for (int i = start; i <= n; i++) // i <= n is a condition to break case that start > n         
    tempResult.add(i)
    backTrack(n, k, result, tempResult, start + 1)
    tempResult.remove(size - 1)
```    
**method 2**: recution + mathematical formula C(n,k)=C(n-1,k-1)+C(n-1,k).          
C(n,k) is divided into two situations.       
i. number n is selected, we only need to select k-1 from n-1 next numbers.          
ii. number n is not selected, and the rest job is selecting k from n-1.         
```
result = new ArrayList<List<Integer>>()
if (k < 0 or k > n) return result
if k = 0 reuslt.add(new empty arraylist)
result = combine(n - 1, k - 1)
for (list: result) list.add(n) //choose n in k th         
result.addAll(combine(n - 1, k))//add situation not choose n in kth
``` 
**follow up**: allow duplicate       
e.g. [1,2], [2,1]       
**essence**: allow duplicate number with different sequence        
avoid duplicate sequence: use boolean array or set             
allow duplicate number: not start from each "start" but 0             

### P254. Factor Combinations
_input_: int number       
_output_: all possible combinations of its factors     
_assumption and constraints_:  **n is always positive**; Factors should be **greater than 1 and less than n**     
_essence_: build and traverse the solution tree, return the list of the leaves nodes           
avoid duplicate factors in different order => use a start variable, the factor after the start should > start          
factor of itself?  12 = 1 * 12 = 2 * 6, factors of 6 should contains 6 but not 1 => unified case including itself                                         
**method 1**:  factors are chosen **from 2 to number**  
base case: the number is 1, if the factor list is more than one number, add to the result     
**avoid duplicate** (pruning): we set the startFactor to increase when we recurse further    
**unified base case**: add number itself as a factor, but we constrain the list size > 1    
**method 2**:  factors are chosen from **2 to sqrt(number)**  
similar to method 1, we add a corner case: n < 3, return result        
**prune out the case when the factor is larger than sqrt(num)**, which needs to be added back          
specifically, **factor is n**, list.add(n); helper(1, result, list, n);list.remove(list.size() - 1);              
**method 3**: factors are iterated from 2 to sqrt(n)         
if i in [2, sqrt(n)] is a factor, we recursively call getFactors(n / i) and get tmpResult <List<List<int>>                
we create a new list {i, n / i}, save it in result,          
iterate each factor list in tmpResult, if i <= list.get(0), list.add(0, i), result.add(list)                   

### 39. Combination Sum               
_input_: a set of candidate numbers (C) (without duplicates) and a target number (T)        
_output_: all unique combinations in C where the candidate numbers sum to T.                 
_assumption_:        
**The same repeated number may be chosen from C unlimited number of times.**       
All numbers (including the target) will be positive integers.
The solution set must not contain duplicate combinations                    
_example_: [2, 3, 6, 7] target = 7 => [[7], [2, 2, 3]]                     
**method**: backTracking with recursion          
sort candidates, each time add a new candidate in list[..., last] we make last >= candidate to avoid duplicate          
prune cases (continue) if candidate <= target         
**trick**:      
list are mutable, each time add a list into result we need to create a new ArrayList<Integer>(tmpResult)        
**way 1**: backtrack(candidates, target, result, tmpResult)               
if (target <= 0) if target = 0, result add tmpResult else return         
when iterate candidate in candidates (e.g. [1,2] for 4, if we break when met 1, we miss 2nd 2 of [2, 2]                     
if current candidate < tmpResult(last), we use continue instead of break incase of missing larger candidate                           
we can prune the target < 0 case during iteration: if candidate > target return (not recursion to next level)           
**way 2**: backtrack(candidates, target, result, tmpResult, start)                    
iterate element at position [start, len - 1] to avoid duplicate and tmpResult[last] <= candidates[start]          
condition in for loop: candidates[i] <= target to prune and avoid recursion on negative target            
next recursion: backtrack(candidates, target, result, tmpResult, **i) (not i + 1 considering repeat use)**         
**follow up**: no repeated use of the same candidate and no duplicate sequence of diff order                   
### 40. Combination Sum II          
_input_: a collection of candidate numbers (C) and a target number (T),      
_output_: find all unique combinations in C where the candidate numbers sums to T.          
_note_: Each number in C may **only be used once** in the combination.
All numbers (including the target) will be positive integers.           
The solution set must not contain duplicate combinations.            
**avoid repeat use**:        
sort the candidates, **if meet a duplicate number continue (same as 90. Subsets II)**         
use start index to indicate current index:   
next recursion** use index + 1** to avoid duplicate list of different order            
condition in for loop: candidates[i] <= target to prune and avoid recursion on negative target            

**follow up of 39**: allow duplicate sequence of different order       
e.g. [1, 2] 4 => 1 1 1 1, 1 1 2, 1 2 1, 2 1 1, 2 2          
### 377. Combination Sum IV (DP)     
_input_: an integer array with **all positive numbers and no duplicates**,         
_output_: find the number of possible combinations that add up to a positive integer target.           

### 216. Combination Sum III      
_input_: integer n and k         
_output_: Find all possible combinations of k numbers that add up to a number n,         
_note_: given that **only numbers from 1 to 9** can be used.         
each combination should be **a unique set of numbers**.              
**essence**: 1 - 9 no duplicate, unique set of k numbers from [1, 9] with sum = n        
个数是固定为k, 类似 77.Combinations(只是排序，对k个数字之和又没有要求)   
**trick**: use start as current startNumber until 9              
backtrack(k, n - i, result, tmpResult, i + 1), **i + 1 instead of start + 1**       
iteration in for loop: i = start to 9 (**inclusive**)          
prune recursion on negative target (i <= 9 and i <= n)            


### 401 binary watch: 用4digit表示hour, 6digit 表示minute
_input_: int num    
_output_: all possible time using the 10 digits         
**method 1**: count set bit number of all possible cases, if the number = n, add into result         
从00：00 ~ 23:59中找set bit个数为n的时间作为result 
hour [0, 11], minute [0, 59], hour << 6 + minute = number represented by 10 digits        
countBit Integer.bitCount(time) = num             
**method 2**: enumerate all possible minutes and hours with bit set number of i and num - i respectively       
D&C:每次找到ibit set的hour set和n - ibit set的minute set, 组合其中valid的时间                      
create two arrays h[4] and m[6], ith number is 1 << i (ith bit value)           
backTrack to get all possible value of time for hours and minutes in two lists       
use two nested loops to generate the valid time list, skip invalid number (hour >= 12 and minute >= 60)               



<a name="b4" />    
     
## Combination with mapping array or selection of fixed length               
### 17. Letter Combinations of a Phone Number           
_input_: a digit string             
_output_: all possible letter combinations that the number could represent.         
_assumption and constraints_: Although the above answer is in lexicographical order, your answer could be in any order you want.           
_corner case_: null input -> empty list        
_essence_: build and traverse the solution tree, return the list of the leaves nodes        
for each index of input, there are mapping[digits.charAt(index)].length() possibilities             
**method 1**: backTracking with recursion + private static final mapping string[]               
backtrack(input, output, tempResult, digitIndex), recIndex is current digit index                   
```  
if digitIndex = digits.length  
  result.add(tempResult) and return   //base case  
for each letter of all mapping[digits[recIndex] - '0']  //recursive call
  tempResult[recIndex] = letter //update tempResult
  backTrack(input, output, tempResult, recIndex + 1)         
```
**method 2**: nested loops + FIFO + new tmpResult each time         
```java
List<String> result = Arrays.asList("");
String[] numbers = new String[] {"0", "1", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"};
for i = 0 up to digit.length - 1 
    int index = Character.getNumericValue(digits.charAt(i)); 
    List<String> tmpResult = new ArrayList<>();
    for (String str: result) 
         for (char c: numbers[index].toCharArray)
             tmpResult.add(str + c)
    result = tmpResult;
return result;
```        
**method 3**: nested loops + FIFO without new tmpResult list each time                      
for each iteration (index), extract the non-updated tempResult from last iteration (result.peek().length == i)         
for the current digit, get the mapped all possibilities, add all possiblities of tempResult + currentLetter            
```
 for i = 0 up to digit.length - 1   
     int index = Character.getNumericValue(digits.charAt(i)); 
     // size = result.size, for i = 0 to size, extract the element, check and update      
     while (result.peek().length() == i) {//when the tempResult is from last iteration     
        String tmpResult = result.remove();//extract the non-updated element
        for (char c : numbers[index].toCharArray())
            result.add(tmpResult + c);
``` 

### 247. Strobogrammatic Number II        
_input_: an integer                    
_output_: all possible letter combinations that has digits size of number.         
_definition_: A strobogrammatic number looks the same when rotated 180 degrees (looked at upside down).         
找出长度为n的所有的对称数:肯定不能一个数一个数的来判断(不高效)
**hint**: Try to use recursion and notice that it should recurse with n - 2 instead of n - 1.
n = 0:   none
n = 1:   0, 1, 8
n = 2:   11, 69, 88, 96
n = 3:   101, 609, 808, 906, 111, 619, 818, 916, 181, 689, 888, 986
n = 4:   1001, 6009, 8008, 9006, 1111, 6119, 8118, 9116, 1691, 6699, 8698, 9696, 1881, 6889, 8888, 9886, 1961, 6969, 8968, 9966
observation: n = k based on n = k - 2, 后者是在前者的基础上每个数字的左右增加了[1 1], [6 9], [8 8], [9 6]，      
note: 当加到了第n层的时候，左右两边不能加[0 0]，因为0不能出现在两位数及多位数的开头，在中间递归的过程中可以在数字左右两边各加上_essence_: from ""(even) or "0/1/8"(odd), each time add two strobogrammatic letter at two ends                  
**tric**: for odd length string, middle number can be "0", "1", "8", outer two numbers cannot be "0""0"            
**method 1**: backTracking with recursion                 
backtrack(input, output, tempResult, recIndex), recIndex is leftSize of substrings to add        
**trick**: if each iteration the current result depend on last result, we can use local list in recursion function         
backTrack(size, curSize), each time return updated tmpResult for next iteration use                               
```  
if recIndex = 0 return list("")
if recIndex = 1 return list("1", "0", "8") 
lastTmpResult = backTrack(size, curSize - 2), result = new list 
for each string s in backTrack(size, curSize - 2)  //recursive call
      if (curSize != size) result.add("0" + s + "0")
      result.add("1/6/8/9" + s + "1/9/8/6") 
return result    
```
**method 2**: nested loops + FIFO + new tmpResult each time         
```
List<String> odd = Arrays.asList("1", "8", "0"), even = Arrays.asList("");
List<String> result = (n & 1) == 1 ? odd : even;
for i = (n & 1) : 2 : n - 2 
    List<String> tmpResult = new ArrayList<>();
    for (String str: result) 
         if (i != n - 2) tmpResult.add("0" + str + "0");
         tmpResult.add("1" + str + "1");
         tmpResult.add("6" + str + "9");
         tmpResult.add("8" + str + "8");
         tmpResult.add("9" + str + "6");
     result = tmpResult;
return result;
``` 
**method 3**: nested loops + FIFO                 
for each iteration (index), extract the non-updated tempResult from last iteration (result.peek().length == i)       
**trick**: need to make result a linked list, declare and initialize (extinc conversion) to linkedList       
```
 LinkedList<String> odd = new LinkedList(Arrays.asList("1", "8", "0")), even = new LinkedList(Arrays.asList(""));
 LinkedList<String> result = (n & 1) == 1 ? odd : even;
 for i = (n & 1) up to n- 2   
     // int size = result.size(), for (int i = 0 to size - 1) extract the one then check and update     
     while (result.peek().length() == i) {//when the tempResult is from last iteration     
        String str = result.remove();//extract the last non updated element
        if (i != n - 2) result.add("0" + str + "0");
        result.add("1" + str + "1");
        result.add("6" + str + "9");
        result.add("8" + str + "8");
        result.add("9" + str + "6");
 return result
```   
### 248. Strobogrammatic Number III         
_input_: two strings represented low and high bound numbers         
**output**: **count** the total strobogrammatic numbers that exist in the range of low <= num <= high.   
**note**: based on 247, we just count the valid number without storing them          
**method 1**: nested loop + new temp list and update  
```
tempResult  = {"","1","0","8"}, result = 0 
for (i = 0: 2: highlen) 
   new list<String>
   for (string s: tmpResult) 
      if (valid(s, low, high)) result++
      if slen < highlen - 2 list.add("0 + s + 0")
      if slen > highlen - 2 or (slen = highlen - 2 and high[0] < 1/6/8/9) continue
      list.add("1/6/8/9 + s + 1/9/8/6")
   tempResult = list
```   
**method 2**: nested loop + extract un updated element  
```
LinkedList tempResult  = {"","1","0","8"}, result = 0 
for (i = 0: 2: highlen) 
   while (tempResult is not empty and (tempResult.peek.length = i or tempResult.peek.length = i + 1)) 
      if (valid(tempResult.peek, low, high)) result++
      s = tempResult.remove()
      if slen < highlen - 2 list.add("0 + s + 0")
      if slen > highlen - 2 or (slen = highlen - 2 and high[0] < 1/6/8/9) continue
      list.add("1/6/8/9 + s + 1/9/8/6")
```   
**method 3**: recursion: check length of tmpResult in [low.length, high.length]                
start from n = 0 and n = 1 {"", "0", "1", "8"}         
```      
result = {0} //用数组保存参数并可以更新，不能用int  
for len = lowLen to highLen 
    findValid(low, high, result, ""/"0"/"1"/"8", len)】
findValid(low, high, result, tmpResult, len) 
if tmpResult.len = len 
   if tmpResult is not Valid return 
   else increment result[0]  
if tmpResult.len > max(len, high.length - 2) return         
findValid(low, high, result, "0/1/6/8/9" + tmpResult + "0/1/9/8/6", len)

notValid function            
tmpResult.startsWith("0") and length > 1,         
tmpResult.length = low and tmpResult.compareTo(low) < 0         
tmpResult.length = high and tmpResult.compareTo(high) < 0  
```          
**method 4**: improve method 3 without iterate each possible length          
since length increase, we only check if the tmpResult's length in [low, high]         
```
findValid(low, high, result, tmpResult)         
if tmpResult.len in [lowLen, highLen] 
   if tmpResult.len = low and tmpResult.compareTo(low) < 0  or tmpResult.len = high and tmpResult.compareTo(high) < 0   return //没有必要再更新了
   //单独提出"0x0"情况是因为虽然不满足要求，但更新后的可能是满足要求的          
   if not the case that 【tmpResult.startsWith("0") and length > 1】result[0]++ 
if tmpResult.len > high.len - 2 return (no need to update)       
findValid(low, high, result, "0/1/6/8/9" + tmpResult + "0/1/9/8/6")         
``` 
**method 5**: improve method 4 by avoid adding invalid cases, use char array instead of string concatenation                      
Construct char arrays from low.length() to high.length()         
Add stro pairs from outside to inside at two ends (two pointers)         
When left > right, add eligible result(use result[0] to store and update result)          
```     
private static char[][] pairs = {{00},{11},{69},{88},{96}} 
~~~~~~~~~~~~~~~~~~~~~~~~   
for len = lowlen to highlen 
    findValid(low, high, result, char[len], left, right)
~~~~~~~~~~~~~~~~~~~~~~~~
find(low, high, result, tmpResult, left(index), right(index)) 
String s = new String(tempResult)
if (left > right) 
     if (slen = lowlen and s.compareTo(low) < 0) or (slen = highlen and s.compareTo(high) > 0) return
     return[0]++, return
for (char[] pair: pairs) {
     if (left == right and pair[left] != pair[right]) continue        
     tempResult[left] = pair[0], tempResult[right] = pair[1] 
     if (tempResult[0] = '0' and tempResult.len > 1) continue
     findValid(low, high, result, tmpResult, left + 1, right - 1)         
``` 

### 22. Generate Parentheses
_input_: int n (n pairs of parentheses)                                
_output_: generate all combinations of well-formed parentheses         
_corner case_: null input -> empty list        
_essence_: build and traverse the solution tree, return the list of the leaves nodes                
**method 1**: based on the () for each position O(n*n!) time and O(n^2) space          
for each String on the current level, there are (String.len + 1) possible String on next level, each with a () added at the position of from 0 to (String.len)th position in the current list.     
adding an element results in a new layer, which depends on last layer (additional space needed for the immediate layer) => this dependece indicates that we can use 3 for loop       
```  
lastResult = new list of list of string 
corner case: if n <= 0 return lastResult     
add () to lastResult, new HashSet to avoid duplicate 
for i = 2 to n       
   new list of String for this iteration      
   for each tmpString in lastResult        
       for each position of 0 to str.length - 1  
           create newString = tmpString.substring(0, pos) + "()" + tmpString.substring(pos)
           use set to avoid duplicate, if not duplicate, add newString to list  
   lastResult = list 
return lastResult
```       
**recursion**: rec(n)         
improve using one set, each time only add () after char a (, then add () + str, return a arrayList of the set         
**trick**: convert a set to a list         
```
new set of string as result         
basecase: n <= 0 return set;                 
get lastResult of string of rec(n - 1)         
for each tmpString of lastResult      
    for each position of 0 to str.length - 1 
         if (str.charAt(i) = '(' 
              create newString = tmpString.substring(0, pos) + "()" + tmpString.substring(pos)
              add newString to result    
    add("()" + tmpString)
return new ArrayList(result)                
``` 
**method 2**: based on the position for each element O(n*n!) time and O(n) space      
backTrack(int leftNum, int rightNum, String tmpResult, List<String> result)              
initial case: there are n ( and n ) left, each time we add a "(" (or ")") at the current position     
check if the constraints satisfied: remainNumOf( < 0 or &&  remainNumOf) < 0 or remainNumOf( > NumOf) return  
check if the end condition (0 ( and 0)) is satisfied, add into the result      
backTrack(int leftNum - 1, int rightNum, String tmpResult, List<String> result)       
backTrack(int leftNum, int rightNum - 1, String tmpResult, List<String> result)      
**trick**: StringBuilder/StringBuffer need to be reset the length after recursive call (since state is stored)     
**method 3**: backTrack with pruning, check constraints before next recursive call          
backTrack(int leftNum, int rightNum, String tmpResult, List<String> result)
check if the end condition (0 ( and 0)) is satisfied, add into the result (the number is remaining number of ())    
check if the constraints are satisfied, make recursive call:          
if remainNumOf( > 0  backTrack(leftNum - 1, rightNum, tmpResult + "(", result)              
if remainNumOf( < remainNumOf)  backTrack(leftNum, rightNum - 1, tmpResult + ")", result)           


<a name="b5" />    
     
## Combination with Partition            
### 93. Restore IP Addresses          
_input_: a string containing only digits            
_output_: restore it by returning all possible valid IP address combinations.           
_essence_: place the three "." among the digits, make the split numbers into 4 valid part with value in [0, 255]        
**method 1**: backTracking with recursion(input, result, tempResult, recIndex)      
each time we remove a part from input, if the part is valid, add it to tempResult + ".", recIndex <= 4 parts          
```       
if (recIndex = 4) //base case   
   if s.length() = 0 //no remaining in input, all digits are partitioned     
       result.add(tempResult.substring(0, tempResult.length - 1) //avoid the last "."
   return 
for i = 1 to 3 //recursive call 
  extract = s.substring(0, k)  
  if extract is valid
     backTrack(s.substring(k), result, tempResult + extract + ".", recIndex + 1)
```       
**method 2**: backTracking with recursion(input, result, tempResult, int recIndex, startIndex)         
recIndex <= 4, partition the input into 4 parts       
each part we try different substring input.substring(startIndex, startIndex + i), i = 1 - 3     
```
if (recIndex = 4) //base case   
   if s.length() = startIndex //no remaining in input, all digits are partitioned     
       result.add(tempResult) 
   return 
for i = 1 up to 3 //recursive call 
   extract = s.substring(startIndex, startIndex + i)  
   if extract is valid
      backTrack(s, result, tempResult + extract + (recIndex == 3? "": "."), recIndex + 1, startIndex + i)
```
**method 3**: nested loops, for each iteration (index) to add ".", we iterate at most 3 digits                       
```
for i = 1 to 4 and i < len - 2  
  final String first = s.substring(0, i)
  if isValid(first) //first is in [0, 255] (len <= 3, if s.startsWith("0") len == 1)       
    for j = 1 to 4 and j + i < len - 1
      final String second = s.substring(i, j)
      if isValid(second)  
        for k = 1 to 4 and k + j + i < len - 1
          final String three = s.substring(j + i, k + j + i), four = s.substring(k + j + i)
          if both three and four are valid 
             result.add(first + "." + second + "." + three + "." + four)
return result
```   


