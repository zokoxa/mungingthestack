# Lab 3: Buffer Overflow
> Hector Soltero

## Installing Debian 3.0 r6 / Compiling vuln.c

Installing an older version of Linux was definitely a ***painful*** part of the process. I was using Hyper-V and had a lot of issues setting it up the first few times. I didn't even know what a partition table was before this lab, but now I know how to write them. I made a partition for Linux and a smaller one for swap. The emulated GPU was painfully slow and would update the screen line by line — I looked for a fix and there wasn't one.

After suffering through the installation and driver installs (I needed the tulip package for networking), I realized there was no way I was getting GitHub to work on a 2002 Debian install. I thought about ways to transfer the file for way too long, because I'd rather spend 2 hours finding a workaround than just type it out in 10 minutes. I ended up serving my downloads folder over a local Python HTTP server and using `wget` on the Debian side. Of course `wget` wasn't preinstalled either, so that turned into a whole thing — I had to eject and remount the ISO to install `wget`, `gcc`, and `gdb` from the disc since there's no internet package manager. It was a strange dance but it worked.

One more thing: old C doesn't let you declare and assign a variable on the same line, so I had to split that up in `vuln.c` before `gcc` would compile it. After that I was finally ready to do the actual exploit.

---

## Understanding What I Was Actually Attacking

The vulnerability lives in `bof()`:

```c
int bof(char *str)
{
    char buffer[BUF_SIZE];  // only 100 bytes
    strcpy(buffer, str);    // copies whatever str is, no questions asked
    return 1;
}
```

`strcpy` doesn't check how long `str` is. The program reads up to 517 bytes from `badfile` and eventually passes it here, so if you put more than 100 bytes in `badfile`, the copy runs past the end of `buffer` and starts overwriting whatever is next on the stack — including the saved return address (EIP), which is what tells the CPU where to go when the function returns.

`dummy_function` is just a spacer — it sits between `main` and `bof` with a 1000-byte buffer to push the stack frames apart and make the layout more predictable for the exploit.

---

## Munging the Stack

There was a lot of trial and error here. I started by opening up `vuln` in GDB and disassembling the functions to get my bearings:

```
(gdb) disas bof
(gdb) disas dummy_function
```

Since I had the source I already knew `bof` was the target — `strcpy` with no bounds check is textbook. I made a `badfile` by hand in nano with around 200 `A`s and set a breakpoint right after the `strcpy` call. When I checked the registers after the overflow, EBP and EIP were both `0x41414141` — `0x41` is `A` in ASCII, so they were completely overwritten. That confirmed the overflow was working.

From there it was just trial and error to find the exact offset where the return address sits. I landed on **49 bytes** — meaning 49 bytes of input gets me right to the point where I can control EIP. Everything after that is my payload.

My exploit builds `badfile` like this:

- **49 NOP bytes** (`0x90`) — these are a "NOP sled." The CPU does nothing when it hits them and just keeps sliding forward until it reaches the shellcode. This gives me a wide landing zone so my return address doesn't need to be exact.
- **60 bytes of shellcode** — x86 opcodes that open `/dev/tty` and then call `execve("/bin/sh")`.

Then I point EIP somewhere into the NOP sled. One thing I had to remember: x86 is little-endian, so the bytes of the address go in backwards. That's something I learned in another class and it actually clicked in a useful way here.

The last piece was `execlp`. After writing `badfile`, the exploit calls `execlp("./vuln", "vuln", NULL)`, which replaces the current process with `vuln`. Since `vuln` is owned by root and has the setuid bit set, it runs with root privileges — and so does the shell that the shellcode spawns. I'm glad I was taking CECS 326 at the same time because I never would have thought to use `execlp` to take over the process otherwise.

**I MUNGED THE STACK**, as stated in the article.

---

### Screenshots

![GDB showing overwritten registers](s1.png)

![Smashed the stack, got root](s2.png)

---

## What Would Have Stopped This

This only worked because the OS had zero modern exploit mitigations. On any Linux system from the last 15 years, these are all on by default:

- **ASLR** — randomizes where the stack lives in memory every run. My hardcoded return address into the NOP sled would be wrong almost every time.
- **NX / DEP** — marks the stack as non-executable. The CPU would crash instead of running my shellcode sitting on the stack.
- **Stack canaries** — a random value is placed between the buffer and EIP before the function runs, then checked before returning. Overflowing past the buffer would corrupt it and the program would abort.

To get past all three on a modern binary you'd need a ROP chain (reusing small pieces of existing executable code) combined with an information leak to defeat ASLR first. That's a completely different level of complexity — this lab was a good foundation for understanding why those protections exist.

---

## References

- Aleph One, *"Smashing the Stack for Fun and Profit"* — [Phrack Issue 49](https://phrack.org/issues/49/14)
- [Serving a directory in Python 3](https://stackoverflow.com/questions/55052811/serve-directory-in-python-3)
