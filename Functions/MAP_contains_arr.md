# Description
Map contains (key[])
# Returns
`true` if successful, otherwise `false`
# Syntax
```PAWN
bool:MAP_contains_arr(Map:map, const key[], key_size = sizeof key)
```
# Example
```PAWN
new Map:map, arr[10] = { 100, ... };
MAP_insert_arr_val(map, arr, _, 1);
printf("Value%s found", (MAP_contains_arr(map, arr) ? ("") : (" not")));
```
