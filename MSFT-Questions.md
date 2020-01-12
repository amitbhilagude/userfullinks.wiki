	1. MSFT common problems
		a. Binary representation of given numberif(n>1)
		    recursive call.
		  Display n>>2  Bitwise operator. Also use bitwise operand (n &1) https://www.geeksforgeeks.org/binary-representation-of-a-given-number/
		b. Find Max in struct array(feet and Inch)
		Iteration in each array and compare with last max temp
		https://www.geeksforgeeks.org/find-max-struct-array/
		c. Find two rectangles overlap
		Draw x and y axis nad then reactngle pointshttps://www.geeksforgeeks.org/find-two-rectangles-overlap/
		d. Calculate difficulty of sentencecount concequtive characters and break if there is vowels
		Also, check if it hard based on vowels and concequtive words count
		https://www.geeksforgeeks.org/calculate-difficulty-sentence/
		
		e. If linked list is circular
		https://www.geeksforgeeks.org/check-if-a-linked-list-is-circular-linked-list/
		
		f. Converting number lying between 1 to 3999https://www.geeksforgeeks.org/converting-decimal-number-lying-between-1-to-3999-to-roman-numerals/
	
	2. SET 1
	https://www.geeksforgeeks.org/microsoft-interview-experience-for-sde-2/
		a. Connect nodes at same level
			i. Parent node left -> parent node right
			ii. Parent node nextright-> parent node nextright-> left if it is not null
			iii. Positive and negative test cases
		b. Decode string recursively
			i. Two stacks one for int and one for char
			ii. Recuresive call from char and int stack
			iii. Positive and negative scenerios
				1) Null check
				2) Length check
				3) Int is two dights
				https://www.geeksforgeeks.org/decode-string-recursively-encoded-count-followed-substring/
		c. Find possible words in phone digits
			i. Two dimensional matrix
			ii. Check number of key press.
			iii. Positive and negative scenerios
				1) Null check
				2) Length check
				3) Key press more than 3 times
				4) Wrong key press
				5) No number key press
				https://www.geeksforgeeks.org/find-possible-words-phone-digits/
		d. Merge Key sorted linked list
			i. Compare each element and store lowest element in list and do recursive with remaining
			ii. Positive and negative
				1) Null check
				2) Length check
				3) First and last element check to avoid recursionhttps://www.geeksforgeeks.org/merge-k-sorted-linked-lists/
		e. Second largest element in BST
			i. Count class and count >2
			ii. Positive and negative
				1) Null check
				2) Is it BST
		f. Design chess gamehttps://www.geeksforgeeks.org/design-a-chess-game/
		g. Load heavy image into small size
			i. https://codeburst.io/5-steps-to-speed-up-your-image-heavy-website-65c874a86966
			ii. Best practices
				1) Only desktop view: Resize image with maximum resolution required
				2) Convert images to WebP Image which is 30% slower
				3) Responsive design
					a) User Image srcset: Provide different url for different size
					b) Add size
				4) Lazy loading
				5) CDN with HTTP/2
				6) Google Pagespeed insights for analysing website
			iii. No option to reduce sizeBitmap decoder get frames and then load one by onehttps://docs.microsoft.com/en-us/dotnet/api/system.windows.media.imaging.bitmapdecoder?view=netframework-4.8
	3. Set 2
	
	https://www.geeksforgeeks.org/microsoft-interview-experience-set-152-idc-software-engineer-ii/amp/
		a. Design shopping cartDatabase design:https://practice.geeksforgeeks.org/problems/design-database-for-e-commerce
		https://practice.geeksforgeeks.org/problems/designing-a-shopping-cart
		Search Service
			i. Azure cognitive search
			ii. Trie node
			iii. Ternary Search tree
			
		b. Car designhttps://circle.visual-paradigm.com/class-diagram-a-car/
		c. Next greater element 
		https://www.google.com/amp/s/www.geeksforgeeks.org/next-greater-element/amp/
		
	4. Set 3
	Set 167https://www.geeksforgeeks.org/microsoft-interview-experience-set-167-7-years-experienced/
	
		a. k frequently words in a given file of huge data.https://www.geeksforgeeks.org/find-the-k-most-frequent-words-from-a-file/
		b. First non-repeated character in character stream of huge data. (Similar question using LL and array)https://www.geeksforgeeks.org/find-first-non-repeating-character-stream-characters/Maintain two character array. One array will have non repeated characters another one will have flag to check repeated or not. Remove node from DLL if it is repeated and set charcter values as repeated List<char> inDLL = new List<char>(); 
		 bool[] repeated = new bool[MAX_CHAR]; 
		c. Url shortning servicehttps://www.geeksforgeeks.org/how-to-design-a-tiny-url-or-url-shortener/
			i. Convert it into base 64 and add them
			ii. Viseversa
			
			
		d. Iland problemhttps://www.geeksforgeeks.org/find-number-of-islands/
			i. Iterach each element in 2D matrix;  nested for each loop
			ii. Create DFS method, Takes input as ith row and column and pass it in DFS method alogn with with Visited 2D matrix
			iii. DFS method will have all possible members in arrays. Rows possiblities and Columns possiblites
			iv. First check if We are checking valid index: IsSafe (Could be scenario it will be array out of index or not neighbour)
			v. Also set visited is true so that we can skip that element for finding nearest element in Ilands
			vi. In Step check if element value is 1, that means it has Ilands and also check if it was not visited earler and increment the count
			
		e. Image compression
			i. To be done using Huffman coding 
			
			
		f. Design calendar view with multiple service
			i. Design classes
			ii. Best merging algorithm 
			iii. Possible values in service
			
		
	
	5. Set 4171https://www.geeksforgeeks.org/microsoft-interview-experience-set-171-experienced/
		a. String is valid or nothttps://www.geeksforgeeks.org/check-if-a-string-has-all-characters-with-same-frequency-with-one-variation-allowed/
			i. Four iteration
				1) One for char array
				2) Second for finding first frequency and count break
				3) Third for finding second frequency and increment count of third frequency break
				4) Fourth for finding if there is one more which makes invalid string or increment first and second
		b. TV Remote with number mapping and channel search
			1   a   b  c
			2   d   e  f         
			3
			4
			5
			6
			
			Input n1, n2
			array elements= new array[9];
			count= 0
			  for(int i = 1; i < 3; i++)                       
			   for(int j=1; j<3; j++)
			
			     array[count]   = matrix[n1, 1]  + Matrix[n2, j]
			     count++;
			      ---------------------------
			Channel
			 Trienode
			-----
			ad-
			ae-
			af-
			-------------
			Final list               
			
			
		c. No of operations in string replace
		d. Threading and abort
		e. Log files with IP and time stamp
		Top elements using MinHip. Last solution
			https://www.geeksforgeeks.org/frequent-word-array-strings/
	6. Set 5114
	https://www.geeksforgeeks.org/microsoft-interview-experience-set-114-2-5-years-experienced-sde2/
		a. DFS optimisation: City and People using Graph.
		b. 
	7. Set 6
	88
	https://www.geeksforgeeks.org/microsoft-idc-interview-experience-set-88-for-sde-2/
		a. Intersection of link list (Circular linked list with any node connection). Implement with fast and slot node however find time complexity?
		b. Longest substring without repeating characters. : user char array and check if it exist then ignore
		c. Remove characters from first string which are present in second string
			i. Set value in same array and remove last character based on last index after iterations
		d. Reverse linked list
		e. BST tree swapping
		
		
	
	8. Set 7
	89https://www.geeksforgeeks.org/microsoft-interview-experience-set-89-for-sde-2/
		a. All Possible BSTs
		b. Find longest string which is not palindrome
		c. Double linked list swap pair wise data
		d. Tool kit nuts and bolts with matching pair
		e. Image compression
		f. Thread Produce and consumer problem (need to implement in c#)
		g. Restaurants near by
	9. Set 8135
	https://www.geeksforgeeks.org/microsoft-interview-experience-set-135-sde-ii/
		a. Book based on page number as input along with cache
		b. Design how many stations exist between 2 stations and trainsNeed to find out solution.
		References:https://www.geeksforgeeks.org/minimum-number-platforms-required-railwaybus-station/https://www.geeksforgeeks.org/maximum-trains-stoppage-can-provided/
		c. Design system like with live feed
		d. Find maximum elements in array which has decreasing and increasing problem. Similar to pivot elementhttps://www.geeksforgeeks.org/find-the-maximum-element-in-an-array-which-is-first-increasing-and-then-decreasing/
		e. Process and Thread questionshttps://www.geeksforgeeks.org/tag/os-processes-threads/
		f. Install Windows on Mac
		https://support.apple.com/en-in/HT201468
	
	10. Set 951
	https://www.geeksforgeeks.org/microsoft-interview-experience-set-151-sde-2-3-5-years-experience/
		a. Place all numbers or characters before alphabetsIteration with another string. Numbers will add at beginning and character will be apended
		b. Character sorting with minumum swaphttps://www.geeksforgeeks.org/sort-string-characters/
		c. Shortest common subsequences
		d. Recursive time complexity and best approaches
		e. Merge two sorted linkedlist (recursive)https://www.geeksforgeeks.org/merge-two-sorted-linked-lists/
		f. Merge file with small memory
		https://www.geeksforgeeks.org/external-sorting/
		g. Max sum in contingous array (Kadane's algorithm)
		https://www.geeksforgeeks.org/largest-sum-contiguous-subarray/
		h. Logging FrameworkRefer in Java to create similar in C#https://www.geeksforgeeks.org/largest-sum-contiguous-subarray/
		i. Event dispatcher
		https://www.geeksforgeeks.org/difference-between-dispatcher-and-scheduler/
		Generic concept for Scheduler and dispatcher. Need to find some details for Event dispatcher
		j. Two stacks in one array
		https://www.geeksforgeeks.org/implement-two-stacks-in-an-array/
		k. Garbage collector
		https://www.geeksforgeeks.org/garbage-collection-in-c-sharp-dot-net-framework/
		l. Project specific
		
		
	
	11. Set 10https://www.geeksforgeeks.org/microsoft-interview-experience-set-112-4-5-years-experienced/
		a. Calendar node in two linked listGet node intersection
		b. Spam filter design https://www.geeksforgeeks.org/project-idea-detection-of-malicious-network-activity/
		c. LCA binary and LCA for BST
		d. Threads
		e. Scheduler design
		f. Find correct localities addresshttps://www.geeksforgeeks.org/spelling-correction-using-k-gram-overlap/
		g. Autocomplete using Trinodehttps://www.geeksforgeeks.org/auto-complete-feature-using-trie/
		h. A 2-d matrix with find nearest element  (Similar like iLand problem)
	12. Set 11https://www.geeksforgeeks.org/microsoft-interview-experience-sde-2-3-years-experienced/
	
	13. Set 12
	https://www.geeksforgeeks.org/dynamic-programming/
	
	
	
	
	
	
	
	
		
		
		
				
		
		
				
		
