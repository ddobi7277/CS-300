CS 300 Portfolio Reflection

1.What was the problem you were solving in the projects for this course?
The main problem was designing and building an advising assistance program for ABC University (ABCU). The advisors needed a fast and efficient way to load a list of computer science courses from a CSV file,
search for specific courses to see their prerequisites, and print the entire curriculum in strict alphanumeric order.

2.How did you approach the problem? Consider why data structures are important to understand.
I approached the problem by first analyzing the Big O time and memory complexity of three different data structures: Vectors, Hash Tables, and Binary Search Trees (BST). 
Understanding data structures was crucial here because each one has a specific strength. While a Hash Table is incredibly fast for searching ($O(1)$), it doesn't keep data ordered. 
A Vector is easy to use but requires expensive sorting algorithms ($O(n \log n)$). I ultimately chose the Binary Search Tree because it naturally keeps the data sorted upon insertion,
allowing us to print the alphanumeric list in $O(n)$ time using an in-order traversal, while still providing fast $O(\log n)$ search times.

3.How did you overcome any roadblocks you encountered while going through the activities or project?
One major roadblock was dealing with the node removal logic in the Binary Search Tree, specifically when trying to remove a node that has two children. I couldn't just delete it without breaking the tree. 
I overcame this by stepping away from the IDE and mapping out the pointer logic on paper, figuring out how to find the minimum value in the right subtree to replace the target node before recursively deleting the duplicate.
Another minor roadblock was dealing with the hidden Byte Order Mark (BOM) characters when reading the CSV file, which I solved by adding a specific check in my parsing loop to clean the string.

4.How has your work on this project expanded your approach to designing software and developing programs?
This project completely shifted my mindset from "just getting the code to work" to "designing for scalability." Before this course, I would have likely just thrown all the data into a standard array or vector without thinking
about the performance cost of searching through it later. Now, I understand that choosing the right underlying data structure is the most important architectural decision you can make before writing a single line of code, 
as it directly impacts how fast the software will run as the dataset grows.

5.How has your work on this project evolved the way you write programs that are maintainable, readable, and adaptable?
Working through the pseudocode milestones before jumping into C++ forced me to make my code much more modular. By separating the logic into distinct methods (like addNode, inOrder, and split for parsing), the program became much easier to read and debug. 
I also focused heavily on using clear, self-documenting variable names and writing inline comments that explain the "why" behind pointer assignments, ensuring that if I (or another developer) look at this GitHub repository six months from now, 
the logic will still make perfect sense.
