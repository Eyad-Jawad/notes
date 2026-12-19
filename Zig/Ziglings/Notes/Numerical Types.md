## Integer Types

There are many integer types in Zig, they are:

```Zig

const a: i8 = -127;
const b: u8 = 255;
const c: i16 = -1000;
.
.
.
const d: u64 = 11;

```

And notice how types are declared.

And also:

```Zig

const a1: u8 = 65;          // decimal
const a2: u8 = 0x41;        // hexadecimal
const a3: u8 = 0o101;       // octal
const a4: u8 = 0b1000001;   // binary
const a5: u8 = 'A';         // ASCII code point literal
const a6: u16 = '\u{0041}'; // Unicode code points can take up to 21 bits

// can also place underscores in numbers to aid readability:
const t1: u32 = 14_689_520 // Ford Model T sales 1909-1927
const t2: u32 = 0xE0_24_F0 // same, in hex pairs

```

## Floating Types

We also have `floats`, Zig supports `IEEE-754` for `float` sizes of `f16`, `f32`, `f64`, `f80`, and `f128`. You can use the integer or scientific notation with:

```Zig

const a1: f32 = 1200;       //    1,200
const a2: f32 = 1.2e+3;     //    1,200
const b1: f32 = -500_000.0; // -500,000
const b2: f32 = -5.0e+5;    // -500,000

// Hex floats can't use the letter 'e' because that's a hex
// digit, so we use a 'p' instead:
const hex: f16 = 0x2A.F7p+3;

```

Also, be careful when assiging floating values to floats, they may be rounded, but worse they could be rounded to `-inf` of `inf`. But in the case of integer values, if they are too big an error will be raised.

## Functions
We have a built-in that is `@addWithOverflow`, it takes two numericals of anytype, and returns a `tuple`, the first is of the input's type, the second is a `bool` or `u1` that is indicating if an overflow happened or not.
`@addWithOverflow(a: anytype, b: anytype) struct { @TypeOf(a, b), u1 }`

There's also `@bitReverse` which does what the name says it does.
`@bitReverse(integer: anytype) T`
