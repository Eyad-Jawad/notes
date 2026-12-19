You can call most of the standard library of C doing:

```Zig

const c = @import("std").c;

c.puts("Noice");

```

You could also make the Zig compiler translate C libraries into Zig:

```Bash

zig translate-c -lc some_header.h
zig run -lc hello_c.zig

```

`l` means link, and `c` is the name of the library

To use `C` functions/structs in `Zig` do:

```Zig

const Pair = extern struct { a: c_int, b: c_int };
extern "097_utils" fn add_then_sub(pair: Pair, third: c_int) callconv(.c) c_int;

```

`extern` means something from outisde, `"097_utils"` is the name of the library/file that will use the function, it points to `lib097_utils.a`, `callconv(.c)` tells the `Zig` compiler to use the `C` calling convention, and finally, `c_int` is a `C` integer type.

To use `Zig` functions/structs in `C` do:

```Zig

export fn just_sub(pair: Pair) callconv(.c) c_int {...}

```

`export` means we want to use this thing from the outside, and then in `C`:

```C

struct Pair {
	int a;
	int b;
};
extern int just_sub(struct Pair pair);

```

Then you can them normally in either side.
