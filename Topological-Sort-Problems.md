### Topological sort     
拓扑排序算法：首先找到任意出度为0的一个顶点，删除它已经所有相邻的边，再找入度为0的顶点。顶点的删除顺序即为拓扑排序，如果还有顶点没有被删除，那么有回路       

### P207 Course Schedule       
_input_:  the total number of courses and a list of prerequisite pairs     
_output_: boolean that it is possible to finish all courses          
_essence_：1) This problem is equivalent to checking if a cycle exists in a directed graph. If a cycle exists, no topological ordering exists and therefore it will be impossible to take all courses.       
2) Topological Sort via DFS/BFS.         
**method 1**: check loop using DFS
use an adjacent list to construct the graph     
using 1) hashing table<C1, list<C2>> or 2) array of ArrayList, C2 depends on C1            
DFS the graph and save the visiting state      
using boolean[] (T: visited/visiting, F: not visit] or int[] (0 not visited, 1 visiting, 2 visited)    
check if a cycle exists (a visiting node is met again)       
**method 2**: Topological Sort via BFS (iteration)       
Use variable zeroInDegree to save the indegree of each course     
use a queue to record the courses with indegree of 0, 
each time we dequeue a course and update the zeroIndgree of each course, and enqueue the course of indegree of 0 after removing the prerequisite course       
compare the count of courses with the indegree of 0 and the count of all courses

### P210 Course Schedule II     
**method 1**: check loop using DFS
use an adjacent list to construct the graph      
using 1) hashing table<C1, list<C2>> or 2) array of ArrayList, C2 depends on C1      
DFS the graph and save the visiting state      
using boolean[] (T: visited/visiting, F: not visit] or int[] (0 not visited, 1 visiting, 2 visited)       
if a cycle exists(a visiting node is met again), return an empty array    
else  push the course into a stack, after traversing all nodes, pop all the courses into the result array     
**method 2**: Topological Sort via BFS (iteration)       
Use a variable inDegree to save the indegree of each course     
use a queue to record the courses with indegree of 0, 
each time we dequeue a course, we insert that course into the result array from back, then we update the indegree of each course, and enqueue the new course of 0indegree without the prerequisite course       
compare the count of courses with the indegree of 0 and the count of all courses        
return an empty array (the count is not the same) or the result array (otherwise)
