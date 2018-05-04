# Description
Map remove (key[] as string)
# Syntax
```PAWN
MAP_remove_str(&Map:map, const key[])
```
# Example
```PAWN
MAP_insert_str_val(map, "This is a test.", 1);
MAP_insert_str_val(map, "foo", 2);
MAP_insert_str_val(map, "bar", 3);
MAP_remove_str(map, "foo");
```
