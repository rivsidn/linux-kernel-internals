KDIR ?= /lib/modules/$(shell uname -r)/build

CONFIG_MODULE_SIG = n

#KVERS = $(shell uname -r)

#kernel modules
obj-m += freed_lock_bug.o

build: kernel_modules

kernel_modules:
	$(MAKE) -C "$(KDIR)" M="$(CURDIR)" modules

clean:
	$(MAKE) -C "$(KDIR)" M="$(CURDIR)" clean

