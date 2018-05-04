# Description
Map contains (key[] as string)
# Returns
`true` if successful, otherwise `false`
# Syntax
```PAWN
bool:MAP_contains_str(Map:map, const key[])
```
Example
```PAWN
new Map:map;
MAP_insert_str_val(map, "This is a test.", 1);
printf("Value%s found", (MAP_contains_str(map, "This is a test.") ? ("") : (" not")));
```
