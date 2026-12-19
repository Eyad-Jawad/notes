An optional value in Zig means maybe it will hold a value in its lifetime, or `null`, using the syntax `?`:

```Zig

var pointer: ?*u8 = null;

// later...

pointer = &someValue;

```

An optional not holding a value is `null`.

You can use the keyword `orelse` to set a value in case a variable is `null`:

```Zig

var something: u8 = canReturnNull() orelse 3;

```

Just like [[Catch Errors]] in [[Error Unions]].
We also have this shorthand `variable.?`, which means `orelse unreachable`:

```Zig

var something = canReturnNull();

// This:
var otherThing = something.?;
// Is the same as:
var otherThing = something orelse unreachable;

```

you can also use `orelse` to run some code, just like `catch`.

If you want to use `.?` with a struct perhaps, you'd need to chain them:

```Zig

struct1.?.x = struct2.?;

```

then you can end up with such a function:

```Zig

fn linkElephants(e1: ?*Elephant, e2: ?*Elephant) void {
	e1.?.tail = e2.?; 
}

```

This takes a [[Pointers|pointer]] to an optional [[Structs|struct]], the `.?` means that assert both are not null and unwraps the null or optional part into a pure [[Structs|struct]] [[Pointers|pointer]], and since it's a [[Structs|struct]] [[Pointers|pointer]] we don't need to do `.*` and immediately call their attributes.
