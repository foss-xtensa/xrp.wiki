### Prerequisites:
- install Android studio (e.g. into ~/Android. This instruction was tested with studio version 2.3.3)
- run AVD manager and create Aarch64-based android virtual device (e.g. for Nexus_5_API_25)
- install Xtensa tools RG-2017.5 (e.g. into /opt/xtensa/XtDevTools/install/tools/RG-2017.5-linux)
- install example vision core visionp6cnn_ao_exls

### The Android emulator:
- see https://android.googlesource.com/platform/external/qemu/+/emu-master-dev/android/docs/DEVELOPMENT.TXT
  for the getting source/building instructions;
- the patch that adds shared memory and XRP device tree entries to the Aarch64 ranchu board is required.
  Apply it to the emu-master-dev/external/qemu
```
$ mkdir emu-master-dev
$ cd emu-master-dev
$ repo init -u https://android.googlesource.com/platform/manifest -b emu-master-dev
$ repo sync
$ cd external/qemu
$ patch -p1 < ../../../0001-hw-arm-ranchu-add-XTSC-shared-memory.patch
$ ./android/rebuild.sh
$ cd ../../..
```
- at this point new android emulator binaries are located in emu-master-dev/external/qemu/objs
- copy them over your ~/Android/Sdk/emulator

### The Android kernel:
- clone it from the https://android.googlesource.com/kernel/goldfish
- use the android-goldfish-3.18 or other appropriate branch;
- use the ranchu_defconfig;
- enable external modules in the kernel config in order to be able to load the driver.
```
$ git clone https://android.googlesource.com/kernel/goldfish -b android-goldfish-3.18
$ make -C goldfish ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=`pwd`/build-kernel ranchu_defconfig
$ sed -i build-kernel/.config -e 's/# CONFIG_MODULES is not set/CONFIG_MODULES=y/'
$ make -C goldfish ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=`pwd`/build-kernel olddefconfig
$ make -C goldfish ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=`pwd`/build-kernel all
```
- at this point the kernel for arm64 ranchu board is built and located in build-kernel/arch/arm64/boot/Image
- copy it or make a link to it from the system image used for your AVD, e.g. ~/Android/Sdk/system-images/android-25/google_apis/arm64-v8a/kernel-ranchu

### The XRP:
- clone it from the https://github.com/foss-xtensa/xrp.git
- see README for build instructions.
```
$ git clone https://github.com/foss-xtensa/xrp.git
$ cd xrp
$ git checkout 562b8c82953a02e2a5be0e03af0c7eb742b9166b
$ cd ..
$ mkdir build-xrp-host
$ cd build-xrp-host
$ ../xrp/configure --host=aarch64-linux-gnu --enable-example CC=aarch64-linux-gnu-gcc
$ make
$ cd ..
```
- at this point userspace test app build-xrp-host/xrp-example/xrp-linux-nat is built
```
$ mkdir build-xrp-dsp
$ cd build-xrp-dsp
$ ../xrp/configure --host=xtensa-elf --enable-dsp --enable-sim --enable-example CC=xt-xcc
$ make DSP_COMM_BASE=0xf0000000
$ mv xrp-example/xrp-dsp-sim{,0}
$ make DSP_COMM_BASE=0xf1000000
$ mv xrp-example/xrp-dsp-sim{,1}
$ cd ..
```
- at this point firmware images build-xrp-dsp/xrp-example/xrp-dsp-sim{0,1} are built
```
$ make -C xrp/xrp-kernel ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- KSRC=`pwd`/build-kernel
```
-- at this point kernel module xrp/xrp-kernel/xrp.ko is built

### Preparing and running:
- build fast simulation firmware, start XTSC;
- start Android simulator;
- use adb root to become root on the device;
- use adb push to copy xrp.ko and xrp-linux-nat to the device;
- run adb shell to log in to the device;
- load kernel module with insmod xrp.ko
- run example.
```
$ /opt/xtensa/XtDevTools/install/tools/RG-2017.5-linux/bin/xtsc-run \
        --xtensa-system=/opt/xtensa/XtDevTools/install/tools/RG-2017.5-linux/config \
        --set_xtsc_parm=turbo=true \
        --define=P6_0_BINARY=build-xrp-dsp/xrp-example/xrp-dsp-sim0 \
        --define=P6_1_BINARY=build-xrp-dsp/xrp-example/xrp-dsp-sim1 \
        --include=xrp/xrp-example/MW-MP/sim/xtsc-run/SubSystem.inc

$ emulator -avd Nexus_5_API_25

$ adb root
$ adb push build-xrp-host/xrp-example/xrp-linux-nat /data
$ adb push xrp/xrp-kernel/xrp.ko /data
$ adb shell
# insmod /data/xrp.ko
# /data/xrp-linux-nat
```
If all goes well the test application prints debug output and terminates with success (0) exit code.