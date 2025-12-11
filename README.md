# Task-7 -- Khanishsuresh

## Task 7:

A process P with PID 5000 starts executing a program that does the following in order:
Prints its own PID as “Before fork: parent PID = 5000”.
Calls fork() once, checks the return value, and in the child prints “Child: my PID = X, parent PID = Y”, while in the parent prints “Parent: my PID = 5000, child PID = X”; the parent then calls wait(NULL) and exits. When you run this program once, the kernel assigns PID 5001 to the child process.List all distinct output lines (with concrete PIDs) that can be produced by this single execution.

<img width="862" height="655" alt="image" src="https://github.com/user-attachments/assets/d462e6da-f0c2-4ce6-bca6-331f81b28a15" />
