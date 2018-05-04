# Description
Map insert (key[], value[] as string)
# Syntax
```PAWN
MAP_insert_arr_str(&Map:map, const key[], key_size = sizeof key, const value[])
```
# Example
```PAWN
new Map:map, arr[10] = { 100, ... };
MAP_insert_arr_str(map, arr, _, "This is a test.");
```
