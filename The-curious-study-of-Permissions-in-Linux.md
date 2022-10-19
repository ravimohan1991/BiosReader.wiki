Imagine that you need to write a program natively in Linux (C for instance) which reads the file with following ```ls -l``` output
```
-r-------- 1 root root 4230 Oct 19 03:29 DMI
```
meaning

File Permissions | User | Group | File Size (bytes) | Last Modified | File Name
------------|---------------|-------------|-------------|-------------|-------------| 
`-r--------` | root | root | 4230 | Oct 19 03:29 | DMI

where we shall focus on the ```File Permissions``` column with appropriate dissection. 

First character is ```-``` indicating "not directory" possibly implying a file (for directory, indicators are ```d```). Next, we focus on next three characters, for linear parsing, which yields ```r--``` indicating read bit is filled and, write & execute bits are not set. These are the permissions (privileges?) for user, which is root in this context. Next three are the same charade for group and the subsequent one are for all the rest of the users.

Now clearly, we, user or group owner of a program, separate from root, need a way to access the contents of DMI, for which there is no legal and even valid way. This is where we will study the concept of ```Access Control``` and apply our understanding into practical use. For reference please read the [paper](https://www.usenix.org/conference/11th-usenix-security-symposium/setuid-demystified) for thorough "embracement" of what is to follow, in the critique of Linux along with Solaris and FreeBSD, for deeper understanding of [Unix systems](https://en.wikipedia.org/wiki/Unix).

The access control on Unix systems is chiefly based on the user or group IDs associated with the process (our native program), which determine what resources ((indirect) tangible or intangible) the program can access and use gracefully. ID are categorized as follows
1. Real ID (identifies the owner of process)
2. Effective ID (most access control decisions, here for reading the file mentioned)
3. Saved ID (caching the user ID. we won't be using that)

Root has the ID 0. Then there is entire gymnastics of setting ```Effective ID``` to that of "priviledged" user's Real ID and whatnot. For our purposes we require that ```Effective ID``` of the current user is set to that of root but with a caveat (or a security measure) being that once the file is read, the ```Effective ID``` is reset to whatever it was in the beginning. Thus we can say that we have "dropped" the privilege.

Let me state a reasonable principle about privileges

**Principle of Least Privileges**

``` 
A process should drop its privileges, as soon as possible, to minimize the risk of system malfunction when unwelcome hook from different process gets engaged deliberately or non-deliberately. 
```
Now the entire discussion is devoted to gather the meaning of words written in the principle above. Furthermore we shall make an attempt to make sense of how we can appropriately implement for our purpose in the program.

First we note that the principle **does not** tell the meaning of ```privileges``` which need be dropped in the first place. The concept of ```temporal contextual sense``` can be invoked which can be interpreted as implying the "fluctuation" (change in access) occurring in the program when compared with the initial access conditions. Clearly after the job is done, a reverse change must occur in order to seal the deal and remove the apparent and real vulnerability.

The ```seteuid``` function provided for Linux (along with FreeBSD and Solaris) is just the tool we shall leverage because of two reasons
1. The [paper](https://www.usenix.org/conference/11th-usenix-security-symposium/setuid-demystified) clearly mentions (page 5, section 5.2) about the clarity of semantics, something people like me find highly satisfying and propagate for general good.
2. I did find an excellent example at [cprogramming](https://cboard.cprogramming.com/linux-programming/166827-temporarily-gain-root-privileges-perform-open-file-post1231093.html#post1231093)
   