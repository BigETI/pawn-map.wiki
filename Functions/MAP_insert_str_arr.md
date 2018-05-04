# Description
Map insert (key[] as string, value)
# Syntax
```PAWN
MAP_insert_str_arr(&Map:map, const key[], const value[], value_size = sizeof value)
```
# Example
```PAWN
new Map:map, arr[10] = { 100, ... };
MAP_insert_str_arr(map, "This is a test.", arr);
```
