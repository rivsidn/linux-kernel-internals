CONFIG_MODULE_SIG = n

KVERS = $(shell uname -r)
KDIR ?= /lib/modules/$(KVERS)/build

#kernel modules
obj-m += ftrace_probe.o

build: kernel_modules

kernel_modules:
	$(MAKE) -C "$(KDIR)" M="$(CURDIR)" modules
#	make -C /lib/modules/$(KVERS)/build M=$(CURDIR) modules

clean:
	$(MAKE) -C "$(KDIR)" M="$(CURDIR)" clean
#	make -C /lib/modules/$(KVERS)/build M=$(CURDIR) clean

