#
# Add for kernel data info send to user space.
#
KBUILD_OPTIONS += CONFIG_OPLUS_FEATURE_GAME_FIRST=m
KBUILD_OPTIONS += CONFIG_OPLUS_GAME_FIRST_IRIS=y
KBUILD_OPTIONS += CONFIG_OPLUS_GAME_FIRST_QOS=y
KBUILD_OPTIONS += CONFIG_OPLUS_GAME_FIRST_QOS_ATHENA=y
KBUILD_OPTIONS += KBUILD_EXTRA_SYMBOLS=$(M)/../../wifi/oplus_connectivity_routerboost/Module.symvers

KERNEL_SRC ?= /lib/modules/$(shell uname -r)/build
M ?= $(shell pwd)
modules modules_install clean:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) $(KBUILD_OPTIONS) $(@)