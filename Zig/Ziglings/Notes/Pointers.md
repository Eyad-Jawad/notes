```Zig

//     FREE ZIG POINTER CHEATSHEET! (Using u8 as the example type.)
//   +---------------+----------------------------------------------+
//   |  u8           |  one u8                                      |
//   |  *u8          |  pointer to one u8                           |
//   |  [2]u8        |  two u8s                                     |
//   |  [*]u8        |  pointer to unknown number of u8s            |
//   |  [*]const u8  |  pointer to unknown number of immutable u8s  |
//   |  *[2]u8       |  pointer to an array of 2 u8s                |
//   |  *const [2]u8 |  pointer to an immutable array of 2 u8s      |
//   |  []u8         |  slice of u8s                                |
//   |  []const u8   |  slice of immutable u8s                      |
//   +---------------+----------------------------------------------+

```

This is how pointer syntax works straight quoted:

```Zig

var foo: u8 = 5; // foo is 5
var bar: *u8 = &foo; // bar is a pointer

```

A cheatsheet given the above declarations:
`u8` the type of a `u8` value
`foo` the value `5`
`*u8` the type of a pointer to a `u8` value
`&foo` a reference to foo
`bar` a pointer to the value at `foo`
 `bar.*` the value 5 (the dereferenced value "at" `bar`)

This is the way to point to a `const` pointer

```Zig

// Ok
const foo: u8 = 5;
const bar: *const u8 = &foo;

```

a `const` pointer means it points to one thing during it's lifetime, a `var` poiner means it can change what it points to during it's lifetime, and depending on what the pointer is pointing to, you can change the pointed to value as well, you cal also do this:

```Zig

var foo: u8 = 5;
const bar: *const u8 = &foo;

```

This way, you can't change `foo` from `bar`.

If you want to declare a pointer and postponing the assignment you can do:

```Zig

var p: u8 = undefined;

```

You can then pass things by reference using `&` to function so they can change them if you wish to:

```Zig

var foo: u8 = 5;
func(&foo);

// foo = 1

fn func(x: *u8) {
	x.* = 1;
}

```

You can reference to structs as well, but you needn't use `struct.*.attribute`, you can do: `struct.attribute`:

```Zig

var someStruct = { .x=1 };
var ps: *Struct = &someStruct

ps.x = 1;

```

You can also make a pointer out of [[Arrays#Slices|slices]], or make a slice out of it:

```Zig

const arr: [4]u8 = [4]u8{ 1, 2, 3, 4 };
const arrPtr: [*]u8 = &arr;
const sliceFromPtr = arrPte[0..4];

```

Know that `arrPtr` doesn't have a known length and you must manage it yourself.

