# Description
Map get array (key)
# Syntax
```PAWN
MAP_get_val_arr(Map:map, key, value[], value_size = sizeof value)
```
# Example
```PAWN
new Map:map, arr1[10] = { 100, ... }, arr2[sizeof arr1];
MAP_insert(map, 1, arr1);
MAP_get_val_arr(map, 1, arr2);
for (new i; i < sizeof arr2; i++)
{
	printf("arr2[%d] = %d", i, arr2[i]);
}
```
