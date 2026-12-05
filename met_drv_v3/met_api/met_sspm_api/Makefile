MET_DRV_DIR := $(if $(wildcard $(O)/../air-modules/met_drv_v3/Module.symvers),$(abspath $(O)/../air-modules/met_drv_v3),$(abspath $(dir $(abspath $(lastword $(MAKEFILE_LIST))))/../..))
extra_symbols := $(MET_DRV_DIR)/Module.symvers
ifneq (,$(wildcard ../../../met_drv_secure_v3))
	extra_symbols += $(abspath $(MET_DRV_DIR)/../met_drv_secure_v3/Module.symvers)
endif

all: PRIVATE_SYMBOLS := $(extra_symbols)
all:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) modules $(KBUILD_OPTIONS) KBUILD_EXTRA_SYMBOLS="$(PRIVATE_SYMBOLS)"

modules_install:
	$(MAKE) M=$(M) -C $(KERNEL_SRC) modules_install

clean:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) clean
