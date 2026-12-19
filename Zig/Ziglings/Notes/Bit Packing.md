Is a way to guarntee the layout and size of unions or struct, be careful of the endianess btw:

```Zig

const FLG = bitpack struct(u8) {
	dict_id: bool,
	reserved: u1 = 0,
	content_checksum: bool,
	content_size: bool,
	block_checksum: bool,
	block_independence: bool,
	version: u2,
};

```
