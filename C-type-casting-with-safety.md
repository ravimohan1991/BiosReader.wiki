It seems that casting amongst the variety of primitive types is a boon when done with proper checking. As usual I shall start with live example. Consider the following code
```C
typedef unsigned int u32;
typedef unsigned char u8;
typedef struct
{
	u32 l;
	u32 h;
} u64;

u8* buf = 'g';
u64 offset = (*(const u64 *)(buf + 0x10));
```

To understand what is happening, let me experiment with simple code
```C
int aVar = 65;
int* intPointer = &aVar;
    
char* charPointer = (char*) intPointer;
    
printf("intPointer address is 0x%x und value is %d\n", intPointer, *intPointer);
printf("charPointer address is 0x%x und value is %c", charPointer, *charPointer);
printf("charPointer address is 0x%x und value is %d", charPointer, *charPointer);
```
The output is
```C
intPointer address is 0x37c93b94 und value is 65
charPointer address is 0x37c93b94 und value is A
charPointer address is 0x37c93b94 und value is 65
```

Few things to note:
1. both ```int``` and ```char``` type pointers point to same address as verified by the output
2. the value printed for de-referenced ```int``` and ```char``` pointers are 65 and A (ASCII respective equivalents)

I am specifically interested in knowing how pointer type-casting (if it is really a thing) happens and what are the implications and or advantages that we can leverage along with programming gymnastics. After some searching on internet I found the following statement
```
when you have an int*, reading and writing via dereferencing the pointer happens in units of sizeof(int) bytes
```
To make sense, we will baptize ourselves with machine code (or x86-64 assembly language for more pedantic ones). The right translation of above code is like so (generated from https://godbolt.org/)

```assembly
push    rbp
        ...
        mov     DWORD PTR [rbp-20], 65 // (along with bells and whistles) corresponds to avar = 65
        lea     rax, [rbp-20]
        mov     QWORD PTR [rbp-8], rax // (along with bells and whistles) corresponds to intPointer = &aVar
        mov     rax, QWORD PTR [rbp-8]
        mov     QWORD PTR [rbp-16], rax
        ...
        mov     eax, 0
        leave
        ret
```

The important lines to note are the equivalent of ```char* charPointer = (char*) intPointer;``` which are

![image](https://user-images.githubusercontent.com/2173654/197914385-cc3b9583-96d2-4d63-8414-7a104dfcac38.png)

It is not very important, in the current context, to be well versed with assembly language (though I have once read that a Programmer worth his salt should be quite familiar with machine code translations, either way!). With that out of the way, let me proceed in deciphering the C to assembly language translations, thus, alleviating the misery of machine code interpretation of type conversions.

It can be seen that ```QWORD PTR [rbp - 8]```, which is representing the address (of ```aVar``` variable), captured within a block of memory (size of ```QWORD```), is being loaded to ```rax``` register. The entire topic of rest of the paragraph is now understanding the meaning of first of the two step machine code. The ```rax``` is a register that stores (or loads, depending on taste of words) the return 64-bit long value. ```rbp``` seems to be the base pointer keeping the record in the global scope. ```QWORD``` defines the size (8 bytes?) of (filled with data = 65) memory at the location (hexadecimal form of) [rbp - 8] (i.e of that of address of ```aVar``` variable value)). This is quite different from ```DWORD``` type memory size (4 bytes?) at the location (hexadecimal form of) [rbp - 20] (i.e of that of ```aVar``` itself) used for move operation. So I know the nature (if I can use the label) of address of variable, which is ```QWORD```, and that of variable itself, which is ```DWORD```, in the context of allotment sizes.

Next, it is clear that ```QWORD``` at memory pointed by PTR [rbp - 16] stores the load of ```rax``` later, thus culminating the so called type-casting procedure with much grace if I may say so (given complete transparency of machine code with no mention of the procedure name itself). Two things to note
1. The data in this context is ```DWORD``` type (here I am not sure how to distinguish C primitive types and machine ```QWORD``` type and all that)
2. The variables, charPointer and intPointer, are of ```QWORD``` type

Long story short, both QWORD PTR [rbp - 8] and QWORD PTR [rbp - 16] have the same data, which is [rbp - 20] (the address of DWORD PTR [rbp-20] filled with value 65). This might seem too obvious to be detailed. Provided there are the usual bells and whistles, of the machine **registers**, this clears the dichotomy of the type conversion being no-dramatic when viewed from machine code side (with the concept of type-safety looming in C/C++ language side). Both ```char``` and ```int``` pointers are essentially same size allotment of memory with address data of same ```DWORD``` (which I am hoping is hexadecimal form of 65).

Now, in the original issue that I am trying to tackle is how the data (in a block of memory) is to be interpreted by a programmer for a good leverage because nothing special is happening from machine POV upon pointer typecasting as we have so noted. For that we need to witness the machine code for de-referencing which is 
```assembly
        mov     rax, QWORD PTR [rbp-16]
        mov     rax, QWORD PTR [rax]
        mov     QWORD PTR [rbp-36], rax
```
corresponding to 
```
u64 someVar = *somePtr;
```
This is effectively saying that the ```rax``` is loading the value, **of a U64** (clearly, not clear in machine code) type block of memory address (whatever it means in C-language language), then moving on to that address itself and loading the **actual value** (of U64 datatype), and finally storing the value to another block of same size, and type (again not so clear from machine code side), thus culminating the concept of de-referencing (making **legit** copy of original data with part type (```DWORD``` and ```QWORD``` sorts)). I write legit because, as should be understandable later, de-referencing in a lazy way could and do have undefined consequences.

So in the mission of understanding the machine meaning of 
```C
u64 offset = (*(const u64 *)(buf + 0x10));
```
from C programmer's POV, we can see it be a two step process
1. Type casting of ```U8``` pointer to ```U64``` pointer which in itself doesn't mean anything since only a copy of address, of the actual data (contained within a memory block) is generated. This interpretation can be thought of as the consequence of machine using ```QWORD``` "type" QWORD PTR (some address) for both the pointers (meaning addresses of single actual data). Whereas C program(mer) can make some higher (?) level images or viewpoints such as pointer data type-cast (if so, certainly it was me). 

2. Now the de-referencing, especially using little-endian format, shall lead to the de-referencing of (8 byte) memory location or address of the (1 byte) block of memory where the original data resides, with a pleasant advantage of compatibility check (32 bit program in 64 bit architecture and sorts, also [see](https://superuser.com/a/1188367)). Again, this is an interpretation (8 byte address de-referencing to get 1 byte) from C programmer side. As far a machine code is concerned or it knows, it is just making a ```QWORD``` copy of everything that is pointed by ```QWORD``` (u64 and typecasted) pointer. C programmer gets the advantage only if he knows how machine code instructions are produced for 8-byte-address-dereferencing-to-get-1-byte-data scenario, which goes something like this
```assembly
mov     rax, QWORD PTR [rbp-8]
movzx   eax, BYTE PTR [rax]
mov     BYTE PTR [rbp-9], al
```
For this we shall dive into the "division of registers" (my personal naming!) mentioned [here](https://www.tutorialspoint.com/assembly_programming/assembly_registers.htm) as a good "toy example" for our current x86-64 code

![image](https://user-images.githubusercontent.com/2173654/198330294-4ab2bdfd-da2a-4d09-9746-70d0469bfdbc.png)

For little-endian format, ```al``` register should contain the lower half of lower half (precisely 1 byte) of ```eax``` register which has the appropriate value, of type unsigned char primitive, ```g``` that we started with!

Final task to translate this machine operation to C programmer's language. Please refer to this [page](https://github.com/ravimohan1991/BiosReader/wiki/Demystifying-the-RAW-BIOS-information).

A distant acquaintance of mine shares some wisdom
```
when you have an int*, reading and writing via dereferencing the pointer happens in units of sizeof(int) bytes
```