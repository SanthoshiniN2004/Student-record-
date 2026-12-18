#Students record management.
The Student Record Management System is a software application designed to efficiently manage and maintain student information in an educational institution. The system helps administrators store, update, retrieve, and delete.
Data: each record has a roll number, a name and a percentage, stored in a singly linked list.
Build: run make to compile all .c files into ./out.
Add (A): appends a record and auto-assigns the next roll number.
Delete (D): removes a record by roll number or by name, and later roll numbers shift down by one.
Show (S): prints all records in a formatted table.
Modify (M): edits a record by roll number, name or percentage, and rejects duplicate roll numbers.
Sort (T): displays the list sorted by name or by percentage, without changing the stored order.
Save/Exit (V/E): saves to data.txt, with a choice to save or not on exit.