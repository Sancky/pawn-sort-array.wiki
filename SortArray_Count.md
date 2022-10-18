# Description
Get the elements count from an sorted array.

# Syntax
```PAWN
SortArray_Count(array[])
```

# Example
```PAWN
new SortedArray:array<10>;

SortArray_Insert(array, 1);
SortArray_Insert(array, 2);
SortArray_Insert(array, 3);
SortArray_Insert(array, 4);

printf("Sorted array have %d elements.", SortArray_Count(array));
``` 

# Returns
Returns the count of the elements from the sorted array.