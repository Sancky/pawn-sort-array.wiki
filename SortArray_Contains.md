# Description
Check if an value exists in a sorted array.

# Syntax
```PAWN
SortArray_Contains(array[], value)
```

# Example
```PAWN
new SortedArray:array<10>;

SortArray_Insert(array, 1);
SortArray_Insert(array, 5);
SortArray_Insert(array, 10);
SortArray_Insert(array, 15);

printf("Sorted array have the element 20: %d", SortArray_Contains(array, 20));
``` 

# Returns
Returns true if value exists, otherwise false.