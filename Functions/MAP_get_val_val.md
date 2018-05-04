# Description
Map get value (key)
# Returns
The value if successful, otherwise `0`
# Syntax
```PAWN
MAP_get_val_val(Map:map, key)
```
# Example
```PAWN
new Map:map;
MAP_insert_val_val(map, 1, 2);
printf("The value for 1 is %d", MAP_get_val_val(map, 1));
```
