The A3 repo is now up!
```git clone bestway:CSCC69_a3.git```

### Task 1: file table
For task 1 we have to implement a file table.
I think that's just an array of pointers to vnodes, with the fd used as an index into the array.
Functions for working with vnodes are in ```vfs.h```.