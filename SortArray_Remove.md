# Description
Remove an value from a sorted array.

# Syntax
```PAWN
SortArray_Remove(array[], value)
```

# Example
```PAWN
new SortedArray:array<10>;

SortArray_Insert(array, 1);
SortArray_Insert(array, 5);
SortArray_Insert(array, 10);
SortArray_Insert(array, 15);

SortArray_Remove(array, 10);
``` 

# Returns
Returns true for success, otherwise false.