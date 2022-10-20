As noted [previously](https://github.com/ravimohan1991/BiosReader/wiki/The-Life-and-Lies-of-the-BIOS), BIOS is effectively "... services that form an abstraction between vendor supplied physical device and its presentation to the consumer...". Until they come up with pure refined version of BIOS reporting mechanism (please see https://www.dmtf.org/standards/smbios), let me assume whatever is being reported is true to some extent. Then the purpose of topic becomes clear. How to present the information to a Human (und not just the [bourgeoisie](https://en.wikipedia.org/wiki/Bourgeoisie) entity) such that it becomes satisfactory in all forms of comprehension.


Now for reference, we shall display a table (from official resource of course)
![image](https://user-images.githubusercontent.com/2173654/196929019-b04198c3-bcb8-40d9-ba48-cfca0816b6d8.png)

The u8 buffer such as
```
_SM3_�\030\003
```
represents SMBIOS version 3 entry point structure. From this we will be extracting useful information such as anchor string, checksum, entry point length (hehe talk about oxymoronic stuff), and whatnot. For that we shall focus the attention towards the [code](https://github.com/ravimohan1991/BiosReader/blob/b5e14cd6c493d03fdb2fcf345665b89c28b47639/src/private/dmidecode.c#L5770)
```
u32 ver;
u64 offset;

/* Don't let checksum run beyond the buffer */
if (buf[0x06] > 0x20)
{
	// Need to understand the working
	fprintf(stderr,
		"Entry point length too large (%u bytes, expected %u).\n",
		(unsigned int)buf[0x06], 0x18U);
	return 0;
}
```
The manual also states
```
The Entry Point Structure and all SMBIOS structures assume a little-endian ordering convention unless
explicitly specified otherwise, such as multibyte numbers (WORD, DWORD, and so on). These structures
are stored with the low-order byte at the lowest address and the high-order byte at the highest address.
```
and
```
The SMBIOS 3.0 (64-bit) entry point, described in clause 5.2.2, allows the SMBIOS structure table to
reside anywhere in 64-bit memory.
```

I need to know what ```h``` in the table means. Assuming some basic unit of bytes in memory, I can make sense of ```buf[0x06]``` which would imply the length of the entry point in bytes (from the table). 
