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
To make sense, we will baptize ourselves with machine code (or assembly language for more pedantic ones). The right translation of above code is like so (generated from https://godbolt.org/)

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

Long story short, both QWORD PTR [rbp - 8] and QWORD PTR [rbp - 16] have the same data, which is [rbp - 20] (the address of DWORD PTR [rbp-20] filled with value 65). This might seem too obvious to be detailed. Provided there are the usual bells and whistles, of the machine **registers**, this clears the dichotomy of the type conversion being no-dramatic when viewed from machine code side (with the concept of type-safety looming in C/C++ language side). Both ```char``` and ```int``` pointers are essentially same size allotment of memory with address data of same ```DWORD``` which I am hoping is hexadecimal form of 65.
