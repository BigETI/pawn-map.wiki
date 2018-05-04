# Description
Map contains (key)
# Returns
`true` if successful, otherwise `false`
# Syntax
```PAWN
bool:MAP_contains_val(Map:map, key)
```
# Example
```PAWN
new Map:map;
MAP_insert_val_val(map, 1, 2);
printf("Value%s found", (MAP_contains_val(map, 1) ? ("") : (" not")));
```
