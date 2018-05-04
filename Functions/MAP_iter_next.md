# Description
Map iterator next
# Returns
Next map iterator from map iterator
# Syntax
```PAWN
Map:MAP_iter_get(Map:map, &Pointer:key_ptr, &Pointer:value_ptr)
```
# Example
```PAWN
new Map:map;
MAP_insert_val_val(map, 1, 2);
MAP_insert_val_val(map, 3, 4);
MAP_insert_val_val(map, 5, 6);
for (new Pointer:key_ptr, Pointer:value_ptr, Map:temp_map = MAP_iter_get(map, key_ptr, value_ptr); temp_map != MAP_NULL; temp_map = MAP_iter_next(temp_map, MAP_NULL, key_ptr, value_ptr))
{
	//
}
```
