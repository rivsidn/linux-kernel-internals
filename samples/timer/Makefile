CONFIG_MODULE_SIG = n

KVERS = $(shell uname -r)
KDIR ?= /lib/modules/$(KVERS)/build

#kernel modules
obj-m += timer.o

build: kernel_modules

kernel_modules:
#	make -C /home/yuchao/workspace/blade/main_longtime/platform/kernel.x86_64 M=$(CURDIR) modules
	$(MAKE) -C "$(KDIR)" M="$(CURDIR)" modules
#	make -C /lib/modules/$(KVERS)/build M=$(CURDIR) modules

clean:
#	make -C /home/yuchao/workspace/blade/main_longtime/platform/kernel.x86_64 M=$(CURDIR) clean
	$(MAKE) -C "$(KDIR)" M="$(CURDIR)" clean
#	make -C /lib/modules/$(KVERS)/build M=$(CURDIR) clean

