# Description
Map get value (key[] as string)
# Returns
The value if successful, otherwise `0`
# Syntax
```PAWN
MAP_get_str_val(Map:map, const key[])
```
# Example
```PAWN
new Map:map;
MAP_insert_str_val(map, "This is a test.", 1);
printf("The value for \"This is a test.\" is %d", MAP_get_str_val(map, "This is a test."));
```
