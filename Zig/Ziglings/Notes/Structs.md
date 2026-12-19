You can define structs this way:

```Zig

const User = struct{
	age: u8,
	something: i16,
};


const idkWhat = User{
	.age = 18,
	.something = -2,
};

```

You can also provide default values:

```Zig

const User = struct{
	age: u8 = 18,
	something: i16,
};

```

You can also have methods in `structs`:

```Zig

const Bar = struct{
    pub fn a(self: Bar) void {}
    pub fn b(this: *Bar, other: u8) void {}
    pub fn c(bar: *const Bar) void {}
};

```

The first argument is an instance of the `struct` itself, it's shape changes for rather clear reasons. The naming of it is just a convention, it doesn't really change anything. This is how they are called:

```Zig

var bar = Bar{};
bar.a() // is equivalent to Bar.a(bar)
bar.b(3) // is equivalent to Bar.b(&bar, 3)
bar.c() // is equivalent to Bar.c(&bar)

```

Know that you can only change the [[Pointers|pointer]] ones, for clear referencing reasons.

The `pub` keyword makes it public to all files, if you remove it the method will be public on the file/module level, and private outside of it, aka uncallable.

By the way, a `const` variable struct is immutable, while in a `var` one, you can change the attributes' values:

```Zig

const a = Bar{ .x=1 };
var b = Bar{};

a.x = 2; // error
b.x = 2; // ok

```


You can have anonymous structs by saying `struct {};`, you can also return one from a function, and then it'll have a name:

```Zig

fn Bar() type {
    return struct {};
}

const MyBar = Bar();  // store the struct type
const bar = Bar() {}; // create instance of the struct

```

You can also leave them completely anonymous using struct literalls:

```Zig

fn bar(foo: anytype) void {
    print("a:{} b:{}\n", .{foo.a, foo.b});
}

bar(.{
    .a = true,
    .b = false,
});

```

You could even leave them nameless and get a #tuple, Zig will count them for you:

```Zig

.{
    false,
    @as(u32, 15),
    @as(f64, 67.12)
}

const foo = .{ true, false };

print("{} {}\n", .{foo.@"0", foo.@"1"});

```

As you can see, print takes a `tuple` as well, so you can do:

```Zig

print("{} {}\n", foo);

```

You can do this by the way to get field names/types:

```Zig

@typeInfo(@TypeOf(tuple)).@"struct".field_names;
@typeInfo(@TypeOf(tuple)).@"struct".field_types;

```

You can combine it with this `@field(lhs: anytype, comptime field_name: []const u8)` and do this: `@field(foo, "x"); // returns the value at foo.x`

```Zig

Anonymous struct literal syntax can also be used to compose an
"anonymous list" with an array type destination:
    const foo: [3]u32 = .{10, 20, 30};

Otherwise it's a "tuple":
    const bar = .{10, 20, 30};

The only difference is the destination type.

```
