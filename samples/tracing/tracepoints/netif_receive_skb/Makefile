obj-m := tracepoint_probe.o
PWD := $(shell pwd)
KVER := $(shell uname -r)
#KDIR := /usr/src/linux-headers-`uname -r`
KDIR ?= /lib/modules/$(shell uname -r)/build

all:
	$(MAKE) -C "$(KDIR)" M="$(CURDIR)" modules

clean:
	rm -rf *.o *.mod *.mod.c *.mod.o *.ko *.symvers *.order *.a .[a-z]*

