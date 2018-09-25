List of seeded faults:
* After line 25: using namespace std;
    * Causes all vector, cout, cin and string calls to be undefined.

* After line 28: stog(), gtos(), and class Student declarations
    * Causes calls to these functions and classes before they are declared (implicit call)

* After line 36: Student class, removed public identifier
    * Causes all functions and members in class to be private (undefined in main)

* Line 49: changed from pointer to value in updateStudent() function declaration
    * Causes parameter mismatch

* Line 63: removed parameters in manageStudent() function declaration
    * Causes parameter mismatch

* Line 74: removed string trash declaration
* After line 87 and 112: remove getline() that gets rid of newline character
    * Causes next cin >> call after an int call to read the remaining newline character, causing logical error

* Line 94 and 100: remove Student scope identifier in function call
    * Causes undefined (implicit) function call

* Line 122 and 127: change correct string variable to incorrect, “name” variable
    * Causes logical error that breaks search by uid or email

* After line 133: remove break
    * Causes manage to terminate program early

* After line 138: remove main() return
    * Causes main() return type to not match defined return type 

* After line 279: remove delete call
    * Causes a memory leak

* After line 308: remove call to clear student list
    * Causes any load to add onto existing list instead of replacing it

* Line 329: rearrange the call to Student constructor
    * Cause the inputted grades to be corresponding to different variables

* After line 331 and 343: removed resource closure
    * Leaves open resource

* Line 342 and 365: change iterator dereference and arrow notation to dot notation
    * Causes logical error as the iterator is stringified instead of the Student

* Line 352: change arrow notation to dot notation
    * Causes syntax error because dereference is a pointer

* Line 364: remove for loop stop condition 
    * Causes infinite loop

* Line 395: change stop condition
    * Causes infinite loop

* Line 378: compare same variable 
    * Always true if condition