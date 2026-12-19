An enum is a named integer value, we use it to clear things up, as well as avoid using the [[unreachable]] in Zig's [[switch]]:

```Zig

const Days = enum {sunday, monday, friday};

const day: Days = Days.sudnay;

switch (day) {
	Days.sunday => {...},
	Days.monday => {...},
	Days.friday => {...},
}

```

No `else` is needed in this situation, that is because there can't be any other situation.

And of course you can number them yourself:

```Zig

const IdkWhat = enum {
	something = 1,
	somethingElse = 3,
	otherThing = 5,
};

```

You can determine the types of the `enum` as well:

```Zig

const Color = enum (u32) {
	red = 0xff0000,
	green = 0x00ff00,
	blue = 0x0000ff,
};

```

There's also that neat `@intFromEnum` that extracts the integer from an enum:

```Zig

const red = @intFromEnum(Color.red);

```