Sentinels are values that terminate arras, pointers, or slices, the compiler takes care of it, but it must be of the same type of data that it terminates.

```Zig

     const a: [4:0]u32       =  [4:0]u32{1, 2, 3, 4};
     const b: [:0]const u32  = &[4:0]u32{1, 2, 3, 4};
     const c: [*:0]const u32 = &[4:0]u32{1, 2, 3, 4};

 Array 'a' stores 5 u32 values, the last of which is 0.
 However the compiler takes care of this housekeeping detail
 for you. You can treat 'a' as a normal array with just 4
 items.

 Slice 'b' is only allowed to point to zero-terminated arrays
 but otherwise works just like a normal slice.

 Pointer 'c' is exactly like the many-item pointers we learned
 about in exercise 054, but it is guaranteed to end in 0.
 Because of this guarantee, we can safely find the end of this
 many-item pointer without knowing its length. (We CAN'T do
 that with regular many-item pointers!).
 
```

A many pointer will stop at the first sentinel, unlike an array with a sentinel that'll print it anyways

There's a function which you can use to find sentinels `sentinel(@TypeOf(VALUE))`

`0` or `null` is a common sentinel, which strings are, `*const [size:0]u8`

```Zig

const a: [5]u8 = "array".*;
const b: *const [16]u8 = "pointer to array";
const c: []const u8 = "slice";
const d: [:0]const u8 = "slice with sentinel";
const e: [*:0]const u8 = "many-item pointer with sentinel";
const f: [*]const u8 = "many-item pointer";

// All but 'f' may be printed. (A many-item pointer without a sentinel is not safe to print because we don't know where it ends!

```

You could also coerce types using `@ptrCast`:

```Zig

const data: [*]const u8 = "Weird Data!";
const printable: [*:0]const u8 = @ptrCast(data);

```
