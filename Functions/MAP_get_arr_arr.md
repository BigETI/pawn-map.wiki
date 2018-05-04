# Description
Map get array (key[])
# Syntax
```PAWN
MAP_get_arr_arr(Map:map, const key[], key_size = sizeof key, value[], value_size = sizeof value)
```
# Example
```PAWN
new Map:map, arr1[10] = { 100, ... }, arr2[20] = {200, ...}, arr3[sizeof arr3];
MAP_insert_arr_arr(map, arr1, _, arr2);
MAP_get_arr_arr(map, arr1, _, arr3);
for (new i; i < sizeof arr3; i++)
{
	printf("arr3[%d] = %d", i, arr3[i]);
}
```
