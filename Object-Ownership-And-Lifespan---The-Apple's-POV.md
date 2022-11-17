Any decent enough (i.e low level enough in this context) programming language, by the very definition should have a graceful management for monitoring the entire life span of objects leading their rightful disposal, least they contribute towards memory leak (most being ridiculed by SOLID programmers!!). In this page, I shall describe Apple's take on just the subject. Please note that the article is heavily influenced, theoretically, by Apple's official [Documentations](https://developer.apple.com/library/archive/documentation/CoreFoundation/Conceptual/CFMemoryMgmt/Concepts/Ownership.html#//apple_ref/doc/uid/20001148-SW1), and practically, by this very library.

For lost ones, let me reinforce the context. The purpose of the library is to report the electronics information of the Turing Machine irrespective of whatever OS or Kernel is forming the abstraction layer (or, the personal lament word, service). For Linux and Windows (and Hackintosh), there is a global standard [SMBIOS](https://www.dmtf.org/standards/smbios) (in infancy?) for the query. For Unix, especially our own MacOS, we have to make extra considerations because not only SMBIOS seems to have no hook over Apple but also Apple being a great proprietary piece of standard agnostic (heh if that be really a term) company Humans ever dealt with (since the advent of Industrial Revolution), it provides its own API for the purpose (coincidence?).

**Definition**: Core Foundation functions have names that indicate an action like so (exhaustive?)
  * Object-creation functions that have ``Create`` embedded in the name.
  * Object-duplication functions that have ``Copy`` embedded in the name.
  * Object-retrival function that have ```Get``` embedded in the name.

Seems like Apple abides by two simple enough rules for the management
1. The Create Rule:

   ```Create``` and ```Copy``` type Core Foundation functions returned objects have ownership in programmer's control

2. The Get Rule

   ```Get``` type Core Foundation functions returned objects don't provide the ownership to the programmer

For the Rule 2, it is suggested, by Apple, to retain the ownership like so
```
someRefVar = CFRetain(someRefVar)
```
and freed, after the task is done, like so
```
CFRelease(someRefVar)
```