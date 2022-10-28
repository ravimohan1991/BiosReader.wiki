As noted [previously](https://github.com/ravimohan1991/BiosReader/wiki/The-Life-and-Lies-of-the-BIOS), BIOS is effectively "... services that form an abstraction between vendor supplied physical device and its presentation to the consumer...". Until they come up with pure refined version of BIOS reporting mechanism (please see https://www.dmtf.org/standards/smbios), let me assume whatever is being reported is true to some extent. Then the purpose of topic becomes clear. How to present the information to a Human (und not just the [bourgeoisie](https://en.wikipedia.org/wiki/Bourgeoisie) entity) such that it becomes satisfactory in all forms of comprehension?


Now for reference, we shall display a table (from official resource of course)
![image](https://user-images.githubusercontent.com/2173654/196929019-b04198c3-bcb8-40d9-ba48-cfca0816b6d8.png)

The program input is usually (for Linux and Windows) sysfs table, which is a ram-based filesystem. The way I understand is that a part of hard-disk can be mounted on ram and, can be read from, written to, with some advantages. In fact a quote from [IBM](https://www.ibm.com/docs/en/linux-on-systems?topic=wysk-representation-in-sysfs) 
```
The memory with which Linux is started is the core memory. On the running Linux system, additional memory can be added as hotplug memory. The Linux kernel requires core memory to allocate its own data structures.

In sysfs, both the core memory of a Linux instance and the available hotplug memory are represented in form of memory blocks of equal size. Each block is represented as a directory of the form /sys/devices/system/memory/memory<n>, where <n> is an integer. You can find out the block size by reading the /sys/devices/system/memory/block_size_bytes attribute.
```

Obtaining the electronics is composed of two parts (again for Linux and Windows)
1. First we look for the entry point, which is ```/sys/firmware/dmi/tables/smbios_entry_point```, which is essentially a reservoir, if I may, of SMBIOS pre-requisites, as displayed in the table, also known as EPS. So we verify the integrity, to be covered later.
2. Next we read the file ```/sys/firmware/dmi/tables/DMI``` which may actually contain the data but we need be vigilant nevertheless because of the lies of [BIOS]((https://github.com/ravimohan1991/BiosReader/wiki/The-Life-and-Lies-of-the-BIOS)).

So starting with EPS, we will be extracting useful information such as anchor string, checksum, entry point length (hehe talk about oxymoronic stuff), and whatnot. For that we shall focus the attention towards the [code](https://github.com/ravimohan1991/BiosReader/blob/b5e14cd6c493d03fdb2fcf345665b89c28b47639/src/private/dmidecode.c#L5770)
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
The [manual](https://www.dmtf.org/sites/default/files/standards/documents/DSP0134_3.6.0.pdf) also states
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
Most x86-64 (64-bit ISAs) evolved out of 32-bit ISAs (AArch64, MIPS64, PowerPC64, etc.), or were 64-bit from the start (Alpha), so "word" could mean 32 bits and even 64 bits according to that logic. In fact to quote [wikipedia](https://en.wikipedia.org/wiki/Word_(computer_architecture)#Size_families)
```
Another example is the x86 family, of which processors of three different word lengths (16-bit, later 32- and 64-bit) have been released, while word continues to designate a 16-bit quantity
```
Hence I shall follow the standard painted later there like so, for the program of course

- word = 2 bytes ((see [here](https://github.com/ravimohan1991/BiosReader/blob/b5e14cd6c493d03fdb2fcf345665b89c28b47639/src/public/types.h#L74)))
- dword = 4 bytes (double word) ((see [here](https://github.com/ravimohan1991/BiosReader/blob/b5e14cd6c493d03fdb2fcf345665b89c28b47639/src/public/types.h#L75)))
- qword = 8 bytes (quad word) ((see [here](https://github.com/ravimohan1991/BiosReader/blob/b5e14cd6c493d03fdb2fcf345665b89c28b47639/src/public/types.h#L76)))

Now let me focus some attention towards the (inevitable) notion of ```Memory Alignment```. Not all CPUs are built same or have same purpose for that matter. One variational parameter is how a piece of memory is accessed by the processor. Some CPUs (ARMv5 CPU for instance) have the pre-fed instructions to access the aligned memory only. Others (x86-64 here, for instance) are agnostic of the alignment. Things become interesting when Endianness is involved, elicited nicely in the [article](https://blog.quarkslab.com/unaligned-accesses-in-cc-what-why-and-solutions-to-do-it-properly.html).

Since I am not planning for mobile platforms in near future, it would be safe to say that I can be alignment agnostic in this program.

Moving on, we [line](https://github.com/ravimohan1991/BiosReader/blob/b5e14cd6c493d03fdb2fcf345665b89c28b47639/src/private/dmidecode.c#L5793)
```
offset = QWORD(buf + 0x10);
``` 
is of particular interest, in the sense, also in accordance with the table, the last section which represents the 64-bit physical starting address of the read-only SMBIOS Structure Table, which **can** start at any **64-bit address**. This area contains all of the SMBIOS structures fully packed together.

From the ```word``` discussion above, we can safely conclude  that the data structure apt for the section is ```QWORD``` (since the instruction mentions 64-bit address). Furthermore, if the program running environment is little-endian, then we don't need any conversion in the first place. The data structure is ([code](https://github.com/ravimohan1991/BiosReader/blob/b5e14cd6c493d03fdb2fcf345665b89c28b47639/src/public/types.h#L47-L50))
```
typedef struct
{
	u32 l;
	u32 h;
} u64;
```
I think we need to make a chart for the sizes of various data-structures we are using and making composition of

1. x86-64 architecture primitive types

Data Structure | Size (in Bytes) | Description | Pointer Size (in Bytes)
------------|---------------|-------------|-------------
`u8` | 1 | Unsigned char | 8
`u16` | 2 | Unsigned short | 8
`u32` | 4 | unsigned int | 8
`i16` | 2 | signed short | 8

Clearly, to make a relevant composite type I can just use the C structure. So as per the [code](https://github.com/ravimohan1991/BiosReader/blob/b5e14cd6c493d03fdb2fcf345665b89c28b47639/src/public/types.h#L74), ```word```, ```dword```, and ```qword``` have sizes of 2, 4, and 8 respectively.

2. x86-32 architecture primitive types, I think, have the same size, except pointer size is half, i.e 4 bytes.

Now the fun begins. Consider a x86-64 architecture system. The ```buf``` (pointer) variable is 8 bytes, ```offset``` is 8 bytes and I see typecasting from ```u8``` pointer to ```u64```. In order to understand what it really (the confluence of machine and human readable code) means, please read the [page](https://github.com/ravimohan1991/BiosReader/wiki/C-Type-Casting,-Machine-POV). Then it should become obvious that, with little-endian format for the buf pointed data, beginning of electronics information or whatever, the above fashion of typecast, when de-referenced, should fill the lower 32 bits of data first then the next 32 bits at higher block (withing ```u64``` type structure). If the obtained data overflows, i.e higher block starts getting filled, we just return with warning. We only expect 32-bit sizes in this sense.

Next we dissect the [line](https://github.com/ravimohan1991/BiosReader/blob/b5e14cd6c493d03fdb2fcf345665b89c28b47639/src/private/dmidecode.c#L5802)
```
dmi_table(((off_t)offset.h << 32) | offset.l,
		DWORD(buf + 0x0C), 0, ver, devmem, flags | FLAG_STOP_AT_EOT);
```
which is a plight to trim off the upper half of ```u64``` type struct and work with the 32-bit part to act as a base (or offset) for subsequent reading of SMBIOS file from that certain defined offset (or base if I may). Again the table can show that the offset of 0x0C is the location of structure size and, since as per the standard of [version 3](https://www.dmtf.org/sites/default/files/standards/documents/DSP0134_3.6.0.pdf) are the absence of such information in the table above, the number of structures is hand-fed 0. Furthermore we provide the extracted version along with the filename containing the actual DMI structures (electronics information), which, for Linux, is "/sys/firmware/dmi/tables/DMI". Finally the flag marking is as follows
1. [FLAG_NO_FILE_OFFSET](https://github.com/ravimohan1991/BiosReader/blob/b5e14cd6c493d03fdb2fcf345665b89c28b47639/src/private/dmidecode.c#L139): As the name suggests (obviously?), should the file be read with zero offset? If yes, then set the flag.
2. [FLAG_STOP_AT_EOT](https://github.com/ravimohan1991/BiosReader/blob/b5e14cd6c493d03fdb2fcf345665b89c28b47639/src/private/dmidecode.c#L140): As per the [standard manual](https://www.dmtf.org/sites/default/files/standards/documents/DSP0134_3.6.0.pdf), page 150, [h](https://github.com/ravimohan1991/BiosReader/blob/b5e14cd6c493d03fdb2fcf345665b89c28b47639/src/public/dmidecode.h#L140).type == 127 marks the end of the table (EOT) for version 3. So we do so [here](https://github.com/ravimohan1991/BiosReader/blob/b5e14cd6c493d03fdb2fcf345665b89c28b47639/src/private/dmidecode.c#L5573)!

So in the routine ```dmi_table```, first the check of version relevancy is performed and after that the parsing is done!

https://www.geeksforgeeks.org/difference-between-const-int-const-int-const-and-int-const/