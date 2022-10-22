As noted [previously](https://github.com/ravimohan1991/BiosReader/wiki/The-Life-and-Lies-of-the-BIOS), BIOS is effectively "... services that form an abstraction between vendor supplied physical device and its presentation to the consumer...". Until they come up with pure refined version of BIOS reporting mechanism (please see https://www.dmtf.org/standards/smbios), let me assume whatever is being reported is true to some extent. Then the purpose of topic becomes clear. How to present the information to a Human (und not just the [bourgeoisie](https://en.wikipedia.org/wiki/Bourgeoisie) entity) such that it becomes satisfactory in all forms of comprehension?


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

I need to know what ```h``` in the table means. Assuming some basic unit of bytes in memory, I can make sense of ```buf[0x06]``` which would imply the length of the entry point in bytes (from the table). We can then use the value for verifying the integrity of the entry point structure like [so](https://github.com/ravimohan1991/BiosReader/blob/b5e14cd6c493d03fdb2fcf345665b89c28b47639/src/private/util.c#L116)
```
int checksum(const u8* buf, size_t len)
{
	u8 sum = 0;
	size_t a;

	for (a = 0; a < len; a++)
		sum += buf[a];
	return (sum == 0);
}
```
by ensuring that the extracted length (of the buffer, mentioned within it) sum totals to 0 (clearly indicated in the table, second row). Once we are sure that data is intact, we can merrily proceed!

Next data structure that we contact with is ```QWORD``` (again clearly mentioned within the table itself). For that we need a crash course on the architecture of processors. At the time of writing, there are two types of [Instruction Set Architecture](https://en.wikipedia.org/wiki/Instruction_set_architecture) (ISA) available on wide ranges of desktops and (meh) laptops.
1. 32-bit computing (colloquially known as x86)
2. 64-bit computing (colloquially known as x86-64)

In x86 terminology/documentation, a "word" is 16 bits because x86 evolved out of 16-bit [8086](https://en.wikipedia.org/wiki/X86).

- x86 word = 2 bytes ((see [here](https://github.com/ravimohan1991/BiosReader/blob/b5e14cd6c493d03fdb2fcf345665b89c28b47639/src/public/types.h#L74)))
- x86 dword = 4 bytes (double word) ((see [here](https://github.com/ravimohan1991/BiosReader/blob/b5e14cd6c493d03fdb2fcf345665b89c28b47639/src/public/types.h#L75)))
- x86 qword = 8 bytes (quad word) ((see [here](https://github.com/ravimohan1991/BiosReader/blob/b5e14cd6c493d03fdb2fcf345665b89c28b47639/src/public/types.h#L76)))

Most x86-64 (64-bit ISAs) evolved out of 32-bit ISAs (AArch64, MIPS64, PowerPC64, etc.), or were 64-bit from the start (Alpha), so "word" means 32 bits in that context.

- x86-64 word = 4 bytes
- x86-64 dword = 8 bytes (double word)
- x86-64 qword = 16 bytes (quad word), if supported at all

Now let me focus some attention towards the (inevitable) notion of ```Memory Alignment```. Not all CPUs are built same or have same purpose for that matter. One variational parameter is how a piece of memory is accessed by the processor. Some CPUs (ARMv5 CPU for instance) have the pre-fed instructions to access the aligned memory only. Others (x86-64 here, for instance) are agnostic of the alignment. Things become interesting when Endianness is involved, elicited nicely in the [article](https://blog.quarkslab.com/unaligned-accesses-in-cc-what-why-and-solutions-to-do-it-properly.html).

Since I am not planning for mobile platforms in near future, it would be safe to say that I can be alignment agnostic in this program.