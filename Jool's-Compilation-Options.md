# Compilation flags

Production code should probably never enable these flags. They are intended for developer consumption.

## Syntax

	make JOOL_FLAGS="[-DDEBUG] [-DJKMEMLEAK] [-DBENCHMARK]"

Only the kernel modules care for `JOOL_FLAGS` at present. (ie. it does nothing on userspace tools.)

## `-DDEBUG`

[Enables verbose translation](https://jool.mx/en/logging.html).

"`make debug`" can be used instead of "`make JOOL_FLAGS=-DDEBUG`", though don't count on it working in future releases.

## `-DJKMEMLEAK`

Compiles into Jool a [kmemleak](http://lxr.free-electrons.com/source/Documentation/kmemleak.txt?v=4.7) ripoff. It keeps track of all allocated objects, so long as they are reserved and released via the [malloc wrappers](https://github.com/NICMx/Jool/blob/v3.5.1/include/nat64/mod/common/wkmalloc.h). Prints any leaks once the module is r-modprobed:

	$ sudo modprobe -r jool
	$ dmesg -t | tail
	Memory leaks:
	struct pktqueue_session: 71011
	struct foo: 123
	struct bar: 5454

Yes, this is an embarrassing half-assed replacement for the real thing, but it can come in handy when you don't have time to compile another kernel. (Distros don't like to ship with kmemleak.)

Just like the original, `-DJKMEMLEAK` is not free: It adds a tree add whenever something is allocated and a tree removal whenever something is destroyed.

## `-DBENCHMARK`

Never mind; this doesn't work anymore. I just queued a TODO to patch it back.