1. Binary Search
	○ For sorted order
		§ https://www.geeksforgeeks.org/binary-search/
                    l=0;r=length-1int mid = l + (r - l) / 2; 
	○ Find square root (better solution at last) https://www.geeksforgeeks.org/square-root-of-an-integer/
	
	○ Guess number higher lowerImplemented in visual studio
	○ Search in rotated sorted array
	 https://www.geeksforgeeks.org/search-an-element-in-a-sorted-and-pivoted-array/
	○ Find Bad version
	○ Find peak element https://www.geeksforgeeks.org/find-minimum-element-in-a-sorted-and-rotated-array/
	○ Last position in sorted array
	https://www.geeksforgeeks.org/find-first-and-last-positions-of-an-element-in-a-sorted-array/
	○ Find K closest element in given value
	https://www.geeksforgeeks.org/find-k-closest-elements-given-value/
 check the difference of left and right element with current elements, smaller difference will have continue traversing
2. Array and strings
	○ Fixed array
	○ Dynamic array implementation
	https://www.geeksforgeeks.org/how-do-dynamic-arrays-work/
3. Greedy Algorithm Technique
https://www.geeksforgeeks.org/greedy-algorithms/ e.g. Knapsack problem
4. Backtracking techniques
https://www.geeksforgeeks.org/backtracking-introduction/ 
5. Dynamic Programming
https://www.geeksforgeeks.org/dynamic-programming/

6. Huffman coding
https://github.com/ntedgi/Huffman-Compression-Algorithm
	§ Data compress algorithms 
		□ Huffman coding
			® Create codes for each character 
			® Codes are calculated using Huffman tree
			® Send messages along with table
7. Find valid string with one difference (Edit distance problem)
	i. Dynamic programming 
		1) Divide problem into sub problems and avoid computing. E.g. fabanoci series.
		2) Memorisation 
		3) Tabulation
8. Depth First Search or DFS for a Graph. These are special technique for Graph and as Tree is also Graph we use this mechanism
	i. Traverse to adjacent vertices and set flat for visited as Graph has circular traversal
9. DFS vs BFS
      1. Depth First search. 
           1. In this search, every node is visited with inorder, preorder or post order traversal
           2. It will return back to the root and then look for rest node so it uses backtracking.
           3. It will only keep track of adjacent nodes only so space is O(1)
           4. We can also use stack for this. so it uses LIFO mechanism
      2. Breadth First search
            1. It will find height nodes and start traversing for every level starting from root.
            2. It will not return back so not uses backtracking
            3. Every visited nodes will be stored in queue so it will require o(n) space
            4. Queue will be dequeue when we reach to the level with the FIFO mechanism
 

