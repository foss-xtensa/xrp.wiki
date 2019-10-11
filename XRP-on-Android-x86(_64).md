XRP may be used on x86_64. In this case some configuration information is provided to the kernel driver by modified Android emulator through the ACPI and some configuration information is hardcoded.
### Prerequisites:
- Android source repo. Prebuilt modified Android emulator and kernels may be synced into it as described [below](#using-prebuilt-emulator-and-kernels).
- install Xtensa tools RG-2017.5 or newer (e.g. into /opt/xtensa/XtDevTools/install/tools/RG-2017.5-linux)
- install example vision core visionp6cnn_ao_exls

### Using prebuilt emulator and kernels
Edit .repo/manifests/default.xml:
- add location for the prebuilts into : `<remote fetch="https://github.com/foss-xtensa" name="cadence-local"/>`
- replace project that provides `path="prebuilts/android-emulator"` with the following: `<project remote="cadence-local" clone-depth="1" groups="pdk-fs" name="androidnn-platform-prebuilts-android-emulator.git" path="prebuilts/android-emulator" revision="10-xtsc-cosim"/>`
- replace project that provides `path="prebuilts/qemu-kernel"` wuth the following: `<project remote="cadence-local" clone-depth="1" groups="pdk" name="androidnn-platform-prebuilts-qemu-kernel.git" path="prebuilts/qemu-kernel" revision="android-10-xrp"/>`

Synchronize repo by running the following commands:
```
$ repo sync -f --force-sync --optimized-fetch -d prebuilts/android-emulator
$ repo sync -f --force-sync --optimized-fetch -d prebuilts/qemu-kernel
```

If this is done before the android build the kernel binaries will be copied by the build process into the `out/target/product/<product-name>` directory. Otherwise `prebuilts/qemu-kernel/x86_64/4.14/kernel-qemu2` may be copied or linked there manually.

### Rebuilding the Android kernel:
With the following steps it is possible to rebuild the kernel image from the source.
- clone it from the https://github.com/foss-xtensa/androidnn-goldfish
- use the branch android-goldfish-4.14-dev-xrp;
- use the config x86_64_ranchu_xrp_defconfig;
```
$ git clone https://github.com/foss-xtensa/androidnn-goldfish.git -b android-goldfish-4.14-dev-xrp
$ make -C goldfish ARCH=x86_64 O=`pwd`/build-x86_64-kernel x86_64_ranchu_xrp_defconfig
$ make -C goldfish ARCH=x86_64 O=`pwd`/build-x86_64-kernel olddefconfig
$ make -C goldfish ARCH=x86_64 O=`pwd`/build-x86_64-kernel all
```
- at this point the kernel for x86_64 ranchu board with integrated XRP driver is built and located in build-x86_64-kernel/arch/x86/boot/bzImage

You may disable XRP and modify the kernel configuration through the usual make menuconfig.

### The XRP:
- clone it from the https://github.com/foss-xtensa/xrp.git
- see README for build instructions.
- integrate its userspace library into the android build system, or for testing build test application statically.

```
$ git clone https://github.com/foss-xtensa/xrp.git
$ mkdir build-android-dsp
$ cd build-android-dsp
$ ../xrp/configure --host=xtensa-elf --disable-host --enable-dsp --enable-standalone --enable-example --disable-threads CC=xt-xcc
$ make DSP_COMM_BASE=0xf0000000 DSP_LSP=`pwd`/../xrp/xrp-example/MW-MP/P6_0/xtensa-elf/lib/sim-stacklocal
$ mv xrp-example/xrp-dsp-standalone{,0}
$ make DSP_COMM_BASE=0xf4000000 DSP_LSP=`pwd`/../xrp/xrp-example/MW-MP/P6_1/xtensa-elf/lib/sim-stacklocal
$ mv xrp-example/xrp-dsp-standalone{,1}
$ cd ..
```
- at this point fast simulation firmware images build-android-dsp/xrp-example/xrp-dsp-standalone{0,1} are built
- note the ```--disable-threads``` part in configure invocation: multiqueue XRP feature cannot be used with android because there's no queue configuration in the ACPI and there's no IRQ delivery to the XTSC.

```
$ mkdir build-android-host-x86_64
$ cd build-android-host-x86_64
$ ../xrp/configure --enable-host --enable-example CFLAGS=-static LDFLAGS=-static
$ make
$ cd ..
```
- at this point static host side example image build-android-host-x86_64/xrp-example/xrp-host-hosted is built

### The XTSC startup script
Modified Android emulator checks for the START_XTSC environment variable and if it's present it starts $START_XTSC. The variable may point to a script that starts XTSC with the firmware image and cleans up /dev/shm when it gets terminated. Here's an example START_XTSC script that should work with XRP example and be placed at the same level as xrp and build-android-dsp directories:
```
#! /bin/bash

function on_exit()
{
        [ -z "$(jobs -p)" ] || kill $(jobs -p)
        echo "Removing these files:"
        ls -la /dev/shm/S*RAM_L.$$
        rm -f /dev/shm/S*RAM_L.$$
}

trap on_exit EXIT

XT_TOOLS=/opt/xtensa/XtDevTools/install/tools/RG-2017.5-linux/XtensaTools
$XT_TOOLS/bin/xtsc-run \
        --xtensa-system=$XT_TOOLS/config \
        --set_xtsc_parm=turbo=true \
        --define=P6_0_BINARY=`dirname "$0"`/build-android-dsp/xrp-example/xrp-dsp-standalone0 \
        --define=P6_1_BINARY=`dirname "$0"`/build-android-dsp/xrp-example/xrp-dsp-standalone1 \
        --define=SYSTEM_RAM_L_NAME=SystemRAM_L.$$ \
        --define=SHARED_RAM_L_NAME=SharedRAM_L.$$ \
        --include=`dirname "$0"`/xrp/xrp-example/MW-MP/sim/xtsc-run/SubSystem.inc
```

### Preparing and running:
- build fast simulation firmware;
- start Android emulator with START_XTSC environment variable pointing to the XTSC startup script;
- use adb root to become root on the device;
- use adb push to copy xrp-host-hosted to the device;
- run adb shell to log in to the device;
- run example.
```
$ START_XTSC=./start_xtsc.sh emulator -qemu -device goldfish_xtsc,addr=0xf0000000,size=0x08000000 &
$ adb root
$ adb push build-android-host-x86_64/xrp-example/xrp-host-hosted /data
$ adb shell
# /data/xrp-host-hosted
```
If all goes well the test application prints debug output and terminates with success (0) exit code.

Use ```goldfish_xtsc,addr=0xf0000000,size=0x08000000,name=...``` to attach QEMU to a custom shared memory file. ```SharedRAM_L``` is used by default when no name is specified.