# Description
Map get pointer and size (key[] as string)
# Returns
Pointer of the value, otherwise [MEM_NULLPTR](https://github.com/BigETI/pawn-memory/wiki/MEM_NULLPTR)
# Syntax
```PAWN
Pointer:MAP_get_ptr_str(Map:map, const key[])
```
# Example
```PAWN
new Map:map, Pointer:ptr;
MAP_insert_str_str(map, "This is a test.", "foo");
ptr = MAP_get_ptr_str(map, "This is a test.");
if (ptr == MEM_NULLPTR)
{
	print("Value not found.");
}
else
{
	printf("Value pointer: 0x%x", _:ptr);
	printf("Value size: %d", MEM_get_size(ptr));
}
```
