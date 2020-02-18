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

screenshots showing your Java Application working (capture screen dumps into a word document) for the following cases:

### D.1: Work Instance 1

Read in entries from database followed by listing. The database must contain a minimum of 5 addresses. Place screenshots of database table and output shown in GUI of program here.

### D.2: Work Instance 2

immediately following D.1 do an addition of new AddressEntry object followed by a listing
Show result in ADRESSBOOKENTRY database table.
Place screenshots of UPDATED (has a new entry) database table AND output shown in GUI of program here.

### D.3: Work Instance 3

immediately folllowing D.2 do a removal of a entry followed by a listing
Place screenshots of UPDATED (has removed an entry) ADDRESSBOOKENTRY database table AND output shown in GUI of program here.

### D.4: Work Instance 4

immediately following D.3 do a find using input that should retrieve at least one entry. Now do a find using input that should retrieve no entries.
Place screenshots of each find here.

# E: Commit History

Screen shots showing the GitHub repository commits, Show Code tree

Section F: Demonstrate Project

Create YouTUBE video and give link in this section
