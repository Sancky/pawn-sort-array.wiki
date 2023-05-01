# Description
Count occurences for a specific element from the sorted array.

# Syntax
```PAWN
SortArray_CountOccurences(array[], value)
```

# Example
```PAWN
new SortedArray:array<10>;

SortArray_Insert(array, 1);
SortArray_Insert(array, 5);
SortArray_Insert(array, 7);
SortArray_Insert(array, 7);
SortArray_Insert(array, 7);
SortArray_Insert(array, 10);
SortArray_Insert(array, 15);

printf("Occurences count for element 7: %d", SortArray_CountOccurences(array, 7));
``` 

# Returns
Returns true if value exists, otherwise false.