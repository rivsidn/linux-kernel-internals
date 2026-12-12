CONFIG_MODULE_SIG = n

KVERS = $(shell uname -r)
KDIR ?= /lib/modules/$(KVERS)/build

#kernel modules
obj-m += stack_trace.o

build: kernel_modules

kernel_modules:
	$(MAKE) -C "$(KDIR)" M="$(CURDIR)" modules

clean:
	$(MAKE) -C "$(KDIR)" M="$(CURDIR)" clean

