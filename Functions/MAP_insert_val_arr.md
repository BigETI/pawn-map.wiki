# Description
Map insert (key, value[])
# Syntax
```PAWN
MAP_insert_val_arr(&Map:map, key, const value[], value_size = sizeof value)
```
# Example
```PAWN
new Map:map, arr[10] = { 100, ... };
MAP_insert_val_arr(map, 1, arr);
```
