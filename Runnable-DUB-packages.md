run.dlang.io supports third-party libraries.
A few examples:

mir
----

```d
/+dub.sdl:
dependency "mir" version="~>1.1.1"
+/
import std.stdio;
import mir.combinatorics;
void main(string[] args)
{
    writeln([1, 2].combinations);
}
```

https://run.dlang.io/is/FIc6rd

mir-algorithm
-------------

```d
/+dub.sdl:
dependency "mir-algorithm" version="~>0.6.14"
+/
import std.stdio;
void main(string[] args)
{
    import mir.ndslice.topology : iota;
    import mir.ndslice.algorithm : reduce;
	auto sl = iota(2, 3);
	size_t(0).reduce!"a + b"(sl).writeln;
}
```

https://run.dlang.io/is/3pNRH8

emsi_containers
----------------

```d
/+dub.sdl:
dependency "emsi_containers" version="~>0.6.0"
+/
import std.stdio;
void main(string[] args)
{
    import containers;
    DynamicArray!int arr;
    arr ~= 1;
    foreach (e; arr)
		e.writeln;
}
```

https://run.dlang.io/is/AOBExl

Miss your favorite library?
---------------------------

Add it here: https://github.com/dlang-tour/core-exec/blob/master/Dockerfile