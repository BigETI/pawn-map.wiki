# Description
Map insert (key[], value)
# Syntax
```PAWN
MAP_insert_arr_val(&Map:map, const key[], key_size = sizeof key, value)
```
# Example
```PAWN
new Map:map, arr[10] = { 100, ... };
MAP_insert_arr_val(map, arr, 1);
```
