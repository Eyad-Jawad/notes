They have a syntax similar to [[Structs]], but they can store one value only at a time:

```Zig

const Foo = union {
    small: u8,
    medium: u32,
    large: u64,
};

var f = Foo{ .small = 5 };
f.small += 5;                  // OKAY
f.medium = 5432;               // ERROR!
f = Foo{ .medium = 5432 };     // OKAY

```

They also allow you to pass perhaps different types to a function:

```Zig

fn fooBar(f: Foo) void { ... }

```

To keep track of them you can use a tagged [[Zig/Ziglings/Notes/Enums|enum]]:

```Zig

const FooTag = enum{ small, medium, large };
const Foo = union(FooTag) {
	small: u8,
	medium: u32,
	large: u64,
};

```

Or better yet, you can just pass an inferred [[Zig/Ziglings/Notes/Enums|enum]] to the `union`:

```Zig

const Foo = union(enum) {
	small: u8,
	medium: u32,
	large: u64,
};

```

Then we can use [[switch]] directly on them:

```Zig

var instance = Foo{ .medium = 2 };

switch (instance) {
	.small => |my_small| func_a(my_small),
	.medium => |my_medium| func_a(my_medium),
	.large => |my_large| func_a(my_large),
}

```

And since they are like [[Structs]], you can add methods to them as well.

You could also use [[comptime]] stuff to do:

```Zig

We can replace this redundant code:

  switch (thing) {
      .a => |a| special(a),
      .b => |b| normal(b),
      .c => |c| normal(c),
      .d => |d| normal(d),
      .e => |e| normal(e),
      ...
  }

With:

  switch (thing) {
      .a => |a| special(a),
      inline else => |t| normal(t),
  }

```

You also can have code like this:

```Zig

pub fn print(self: Insect) void {
    switch (self) {
        inline else => |case| return case.print(),
    }
}

```
