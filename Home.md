# A: Description

### A.1: State of System

At the moment, all components of the system are fully functional. The AddressBookApplication class can handle all user commands including bad user entry, and all commands work as intended. 

### A.2: List of Classes

* AddressBookApplication: Driver class which contains a single AddressBook as well as the main method. Contains a switch statement to process user commands handed to the AddressBookApplication from static Menu class methods.
* AddressBook: Contains a sorted Java ArrayList of AddressEntries and performs all operations to manipulate the ArrayList. All operations are at most O(n), where n is the number of entries in the AddressBook. The means of achieving O(n) are outlined below in 'AddressEntry' 
* AddressEntry: Because additions are made into their sorted positions, there is no need to write any additional comparators or sorting methods for the AddressEntry class. Additions, removals, and finds are all O(n), as they simply iterate through the list once until they reach their desired position(s). At worse, they traverse the entire list of n elements a single time, giving O(n) behavior for all operations. By always keeping the list sorted, we eliminate the need for any slower O(nlogn) sorting algorithms.
* Menu: Contains static prompt methods for reading basic user input, as well as reading user commands for addition, removal, find, read from file, listing, and quitting. Also handles bad user input.

# B: JavaDoc URL

[My JavaDoc Index](http://csweb01.csueastbay.edu/~su5756/Docs/)

# C: UML/Design: contains the following
### C.1: UML Class Hierarchy Diagram

![UML Class Hierarchy Diagram](https://github.com/One2Remember/Gallegos_AddressBook/blob/master/img/Project_1_UML_Class.png)

# D: Working Screenshots 

[Word Doc with Screenshot dump (Open with MS Word!)](https://github.com/One2Remember/Gallegos_AddressBook/blob/master/Working.doc)

### D.1: Work Instance 1

![Part 1](https://github.com/One2Remember/Gallegos_AddressBook/blob/master/img/d1.1.PNG)
![Part 2](https://github.com/One2Remember/Gallegos_AddressBook/blob/master/img/d1.2.PNG)

### D.2: Work Instance 2

![Part 1](https://github.com/One2Remember/Gallegos_AddressBook/blob/master/img/d2.1.PNG)
![Part 2](https://github.com/One2Remember/Gallegos_AddressBook/blob/master/img/d2.2.PNG)
![Part 3](https://github.com/One2Remember/Gallegos_AddressBook/blob/master/img/d2.3.PNG)

### D.3: Work Instance 3

![Part 1](https://github.com/One2Remember/Gallegos_AddressBook/blob/master/img/d3.1.PNG)
![Part 2](https://github.com/One2Remember/Gallegos_AddressBook/blob/master/img/d3.2.PNG)
![Part 3](https://github.com/One2Remember/Gallegos_AddressBook/blob/master/img/d3.3.PNG)

### D.4: Work Instance 4

![Part 1](https://github.com/One2Remember/Gallegos_AddressBook/blob/master/img/d4.1.PNG)
![Part 2](https://github.com/One2Remember/Gallegos_AddressBook/blob/master/img/d4.2.PNG)

# E: Commit History

![Part 1](https://github.com/One2Remember/Gallegos_AddressBook/blob/master/img/commit_1.PNG)
![Part 2](https://github.com/One2Remember/Gallegos_AddressBook/blob/master/img/commit_2.PNG)

Section F: Demonstrate Project

[Link to Youtube Video](https://www.youtube.com/watch?v=wU38vKQcJeA)
