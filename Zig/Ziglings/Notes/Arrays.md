# Declaration

You can declare arrays in Zig like this:

```Zig

const arr: [3]u8 = [3]u8{ 3, 12, 122 };

```

Or you can let the compiler figure out the type of the left variable from the right one:

```Zig

const arr = [3]u8{ 3, 12, 122 };

```

Or even, you can let the compiler figure out the length as well by using `[_]`:

```Zig

const arr = [_]u8{ 3, 12, 122 };

```

By the way, `arr` can be a `var`, and you can change its values as well:

```Zig

var arr = [_]u8{ 1, 2, 3};
arr[2] = 4;

```

It also can be any other type other than `u8`; `u16`, `i32`, etc.
# Length

To get the length of a variable you can call:

```Zig

const lenght = arr.len;

```

# Concatenation

You can concatinate arrays using `++`:

```Zig

const a = [_]u8{ 1, 2 };
const b = [_]u8{ 3, 4 };

const c = a ++ b + [_]u8{ 5 }; // { 1, 2, 3, 4, 5}

```

You can also concatenate strings, but they would turn into arrays so put that in mind.

```Zig

const first_name = "Eyad";
const second_name = "Jawad";

const full_name = first_name ++ .{ ' ' } ++ second_name;

```

# Empty Array

You can declare an empty array and later populate it with values using the `undefined` keyword:

```Zig

var a: [5]i16 = undefined;

```

## Slices

You can also slice arrays, like this:
```Zig

var digits = [10]u8{ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };

const foo = digits[0..1];  // 0
const bar = digits[3..9];  // 3 4 5 6 7 8
const baz = digits[5..9];  // 5 6 7 8
const all = digits[0..];   // 0 1 2 3 4 5 6 7 8 9

```

Know that slices are of type `[]u8`, and they are passed like this to function:

```Zig

fn func(slice: []u8) void {
	// do work...
}

func(slice);

```

## Populate

You can populate an array however you want, but there's a built-in that assigns a default value:

```Zig

const arr: [20]u8 = @splat(0);

```

