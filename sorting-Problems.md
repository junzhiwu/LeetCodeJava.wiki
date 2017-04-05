//method 1: sort two arrays, then use two pointers and hashes O(nlogn) time and O(n) space
//method 2: sort one array, then use binary search for unique value of another array in the sorted array O(nlogn) time and O(1) space
//method 3 :use two hashSet, one is to get the unique number in one array, the other is to get the unique intersection, then created array and copy the result number in it and return  O(n) time and O(n) space
//method 4: use one hash set (attention for the duplicate in longer array to avoid repeating) O(n) time and O(n) space