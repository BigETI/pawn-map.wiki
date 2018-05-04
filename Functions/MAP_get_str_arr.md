# Description
Map get array (key[] as string)
# Syntax
```PAWN
MAP_get_str_arr(Map:map, const key[], value[], value_size = sizeof value)
```
# Example
```PAWN
new Map:map, arr[10] = { 100, ... }, arr2[sizeof arr1];
MAP_insert_str_arr(map, "This is a test.", arr1);
MAP_get_str_arr(map, "This is a test.", arr2);
for (new i; i < sizeof arr2; i++)
{
	printf("arr2[%d] = %d", i, arr2[i]);
}
```
or
```PAWN
new Map:map, str[4];
MAP_insert_str_arr(map, "This is a test.", "foo");
MAP_get_str_arr(map, "This is a test.", str);
printf("The value for \"This is a test.\" is \"%s\"", str);
```
