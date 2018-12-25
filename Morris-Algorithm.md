## Morris Algorithm: traverse the tree without using stack and recursion
```Idea```: find in-order predecessor and link it to in order successor, then modify back to the original tree     
```key```: when to process node (link or unlink)

### Inorder traverse: left -> cur -> right  
#### process during unlink(modify back)
```
while cur != null //cur -> right
    if cur.left == null
        process cur node
        cur = cur.right
    else 
        inorderSuccessor = cur.left 
        while inorderSuccessor.right != null and inorderSuccessor.right!= cur
            inorderSuccessor = inorderSuccessor.right 
        if inorderSuccessor.right == null //link
            inorderSuccessor.right = cur
            cur = cur.left
        else // process and unlink
            process cur node
            inorderSuccessor.right = null
            cur = cur.right
```

### Preorder tarverse: cur -> left -> right    
#### process when link    
```
while cur != null //cur -> right
    if cur.left == null
        process cur node
        cur = cur.right
    else 
        inorderSuccessor = cur.left
        while inorderSuccessor.right != null and inorderSuccessor.right!= cur
            inorderSuccessor = inorderSuccessor.right 
        if inorderSuccessor.right == null //link and process
            process cur node 
            inorderSuccessor.right = cur 
            cur = cur.left
        else //unlink
            inorderSuccessor.right = null
            cur = cur.right 
```
### Modify Morris traversal for post-order traverse    
``` 
post-order: left-right-cur => reverse(cur-right-left) which is inversed pre-order(cur-left-right)      
Morris traversal but check right child branch first   
``` 
#### only apply to (get the sequence, not process on the fly)     
```
while cur != null //cur -> right    
    if cur.right == null
        add cur.val into sequence
        cur = cur.left
    else 
        inversedInorderSuccessor = cur.right 
        while inversedInorderSuccessor.left != null and inversedInorderSuccessor.left!= cur
            inversedInorderSuccessor = inversedInorderSuccessor.left 
        if inversedInorderSuccessor.left == null // process and link
            add cur.val into sequence
            inversedInorderSuccessor.left = cur
            cur = cur.right
        else // unlink
            inversedInorderSuccessor.left = null
            cur = cur.left
reverse sequence
```