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
        mov     rbp, rsp
        sub     rsp, 32
        mov     DWORD PTR [rbp-20], 65
        lea     rax, [rbp-20]
        mov     QWORD PTR [rbp-8], rax
        mov     rax, QWORD PTR [rbp-8]
        mov     QWORD PTR [rbp-16], rax
        mov     rax, QWORD PTR [rbp-8]
        mov     edx, DWORD PTR [rax]
        mov     rax, QWORD PTR [rbp-8]
        mov     rsi, rax
        mov     edi, OFFSET FLAT:.LC0
        mov     eax, 0
        call    printf
        mov     rax, QWORD PTR [rbp-16]
        movzx   eax, BYTE PTR [rax]
        movsx   edx, al
        mov     rax, QWORD PTR [rbp-16]
        mov     rsi, rax
        mov     edi, OFFSET FLAT:.LC1
        mov     eax, 0
        call    printf
        mov     eax, 0
        leave
        ret
```