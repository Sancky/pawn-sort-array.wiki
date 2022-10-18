# Description
Clear an sorted array.

# Syntax
```PAWN
SortArray_Clear(array[])
```

# Example
```PAWN
new SortedArray:array<10>;

SortArray_Insert(array, 1);
SortArray_Insert(array, 5);
SortArray_Insert(array, 10);
SortArray_Insert(array, 15);

SortArray_Clear(array);
``` 

# Returns
Doesn't return anything.