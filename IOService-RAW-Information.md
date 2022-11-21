Since Apple has separate electronics detection algorithm from our [SMBIOS](https://www.dmtf.org/standards/smbios) and I don't see any different way of obtaining the electronics information than, as put forward by my learned [friend](https://developer.apple.com/forums/thread/717250?answerId=736383022#736383022), "rummange" through the registered services. We will be iterating over the ```IOPlatformDevice``` class type of services assuming all the BiosReader's data structures be filled (don't quote me on that). This page is heavily influenced by Apple's official documentation [this](https://developer.apple.com/library/archive/documentation/DeviceDrivers/Conceptual/AccessingHardware/AH_Device_Access_IOKit/AH_Device_Access_IOKit.html) and [this](https://developer.apple.com/library/archive/documentation/DeviceDrivers/Conceptual/AccessingHardware/AH_Finding_Devices/AH_Finding_Devices.html). The Apple's API is written in Objective-C and we shall make use of interface with C style coding (although someone on Discord claims that Objective-C encapsulates C in effect).

So the IORegistryExplorer reports a CPU property (for my M1 MacBook Pro) like so

Property    |      Type     |    Value
------------|---------------|-------------
`l2-cache-size` | Data | <00 00 40 00>

From the table is "obvious" (see the [post](https://developer.apple.com/forums/thread/717250?answerId=736383022#736383022)) that the value format is little-endian. I need to understand. In my works I have found whenever there is an interpretational subject it becomes a conversation based on context with varying levels of priority like so
1. First person
2. Third person
3. Second person

Now since an _Apple official_ is writing the post on 16 November 2022, we can safely assume that they are talking with [64-bit computing](https://github.com/ravimohan1991/BiosReader/wiki/Demystifying-the-RAW-BIOS-information) architecture in mind. Furthermore let me think about the hexadecimal representation of an unsigned int. Whether to read left-to-right, which in this context be BE (Big Endian), or right-to-left LE (Little Endian). The table so generated is

Value | Interpretation | Meaning
------|----------------|--------
<00 00 40 00> | Big Endian | 16384
<00 00 40 00> | Little Endian | 4194304

Now the Apple official further suggests a way to verify by using a command
```
sysctl -a | grep "hw.*cache" 
```
which spits the following output
```
hw.perflevel0.l1icachesize: 196608
hw.perflevel0.l1dcachesize: 131072
hw.perflevel0.l2cachesize: 12582912
hw.perflevel1.l1icachesize: 131072
hw.perflevel1.l1dcachesize: 65536
hw.perflevel1.l2cachesize: 4194304
hw.cacheconfig: 8 1 4 0 0 0 0 0 0 0
hw.cachesize: 3707813888 65536 4194304 0 0 0 0 0 0 0
hw.cachelinesize: 128
hw.l1icachesize: 131072
hw.l1dcachesize: 65536
hw.l2cachesize: 4194304
```
providing a concluding proof of Little-Endianess of the data.

The Apple official presents the following C code for extracting value with LE interpretation
```
NSData * data = … something …
uint32_t value = * (const uint32_t *) data.bytes;
```
Apple's take on ```bytes``` method is
```
The -bytes method returns a pointer to a contiguous region of memory managed by the receiver.
```
For the purpose of practicality consider the following pointer of data-type ```(__NSCFData)```. For what is happening under the hoods, we need to first understand the Apple's primitive and or non-primitive types, if I may consider so. For native applications, Apple provides a [```Foundation```](https://developer.apple.com/documentation/foundation) framework which acts as a base layer for data structures along with networking and whatnot utilities (read services) for application development.
Another concept is [toll-free bridging](https://developer.apple.com/library/archive/documentation/General/Conceptual/CocoaEncyclopedia/Toll-FreeBridgin/Toll-FreeBridgin.html) which allows interchangeable use of ```CF``` and ```NF``` datatypes.

```CF``` stands for Core-Foundation with corresponding data-type example [```CFData```](https://developer.apple.com/documentation/corefoundation/cfdata/). ```NS``` is for Foundation framework  with corresponding data-type [```NSData```](https://developer.apple.com/documentation/foundation/nsdata). I still don't understand ```__NSCFData```, so let me proceed with the assumption that the type is ```NSData```. The the ```.bytes``` member function just returns the pointer to the relevant (contiguous) section of memory past which we can proceed normally like [so](https://github.com/ravimohan1991/BiosReader/blob/69932df5d08e9f174dee5d01d372f147ad806b42/src/private/dmidecode.c#L1310)
```C
const u8* p = data + 0x08;
...
u16 dx = WORD(p);
```
Here ```p``` variable is the analogous form of ```.bytes``` returned variable.



 


