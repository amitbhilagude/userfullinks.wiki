1. DFS vs BFS
   1. In this search, every node is visited with inorder, preorder or post order traversal
   2. It will return back to the root and then look for rest node so it uses backtracking.
   3. It will only keep track of adjacent nodes only so space is O(1)
   4. We can also use stack for this. so it uses LIFO mechanism
2. Breadth First search
   1. It will find height nodes and start traversing for every level starting from root.
   2. It will not return back so not uses backtracking
   3. Every visited nodes will be stored in queue so it will require o(n) space
   4. Queue will be dequeue when we reach to the level with the FIFO mechanism 
3. Tree recursive algorithm uses many techniques. InOrder, PreOrder and PostOrder.  For recusion we use DFS
   1. InOrder, Go to node->left;validation  of current node;node->right
   2. PreOrder, validation of current node->Go to node->left;Go to node->right
   3. PostOrder, node->left;node->right and then node validations
4. Dynamics Programming
   1. Devide problems into subproblems and use already computed  value for overlapping subproblem
           
