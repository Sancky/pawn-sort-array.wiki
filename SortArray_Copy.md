# Description
Copy an sorted array in another.

# Syntax
```PAWN
SortArray_Copy(dest[], source[])
```

# Example
```PAWN
new SortedArray:array<10>;

SortArray_Insert(array, 1);
SortArray_Insert(array, 5);
SortArray_Insert(array, 10);
SortArray_Insert(array, 15);

new SortedArray:copy<10>;

SortArray_Copy(copy, array);
``` 

# Returns
Doesn't return anything.

# Remarks
* Both sorted arrays needs to have the same size.