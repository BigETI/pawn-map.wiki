# Description
Map remove (key)
# Syntax
```PAWN
MAP_remove_val(&Map:map, key)
```
# Example
```PAWN
new Map:map;
MAP_insert_val_val(map, 1, 2);
MAP_insert_val_val(map, 3, 4);
MAP_insert_val_val(map, 5, 6);
MAP_remove_val(map, 3);
```
