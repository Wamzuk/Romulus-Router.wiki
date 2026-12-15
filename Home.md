Welcome to the Romulus-Router wiki!

<img width="606" height="655" alt="RRLogo" src="https://github.com/user-attachments/assets/ea37d468-6326-45f9-bccd-42834a34fa5b" />

Romulus Router is a routing application that accepts a map of a particular area and provides the fastest path to the destination. 

The program exists as a showcase of multiple data structures:
* A K-Dimensional Tree sections off the loaded map for routing to further improve the performance of binary searching in finding the most direct route from one point to another.
* A Dijkstra Min Heap functions as a priority queue to compute nodes as continuous paths.
* A stack works in tandem with the min heap to recurse through the structure.
* Binary search tree used to consolidate nodes as one intersection as a map or logically sound efficiency.

These structures (With the K-D Tree as the focal structure of the program) are compared to a brute force design to illustrate the efficiency of the program.

_The project, while efficient with even large scale files, is designed for small map files for the sake of presentation._

