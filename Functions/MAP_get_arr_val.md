# Description
Map get value (key[])
# Returns
The value if successful, otherwise `0`
# Syntax
```PAWN
MAP_get_arr_val(Map:map, const key[], key_size = sizeof key)
```
# Example
```PAWN
new Map:map, arr[10] = { 100, ... };
MAP_insert_arr_val(map, arr, _, 1);
printf("The value for arr is %d", MAP_get_arr_val(map, arr));
```
