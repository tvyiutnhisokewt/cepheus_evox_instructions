![](https://raw.githubusercontent.com/Evolution-X/manifest/vic/Banner.png)

# Installing Evolution X on Xiaomi Mi 9 (cepheus)

You need to perform a clean flash when coming from Evolution X 10 or any other ROMs due to device tree changes.

Check out [Evolution X website](https://evolution-x.org/devices/cepheus), XDA thread or Discord for instructions.

# Obtaining root (recommended): KernelSU-Next with susfs4ksu

You can either download and flash a prebuilt AnyKernel zip, or you can build the kernel yourself.

## Download prebuilt AnyKernel zip

Check out [Releases](https://github.com/tvyiutnhisokewt/cepheus_evox_instructions/releases/latest) to download.

## Build your own kernel image

- You will need to have at least some Linux knowledge to build it yourself.

- Requirements:

    * Ubuntu, Debian, Arch Linux, or any other Linux distributions/enviroments that can build a Linux kernel

    * At least 20GB of free storage. A decent CPU with a good amount of RAM (about 8GB) is recommended.

    * Clang 19.0.1: Change [this](https://github.com/Evolution-X-Devices/kernel_xiaomi_cepheus/blob/943ec5b1ef05301e33f3bcdca201e002eed24f68/build_ksun_susfs.sh#L9C1-L9C79) line of the script

        If you've already synced Evolution X source code, adapt to `/path/to/evox/prebuilts/clang/host/linux-x86/clang-r536225/bin`

        If you don't have it, refer to [AOSP clang repository](https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86/), clone it (use `git clone ... --depth=1` for less size) and adapt to `/path/to/aosp-clang-repo/clang-r536225/bin`

    * [Clone kernel repository](https://github.com/Evolution-X-Devices/kernel_xiaomi_cepheus)

- Steps:

    * cd to the kernel repo

    * `./build_ksun_susfs.sh`

    * #KeepEvolving

# Obtaining root: Magisk

- Get the boot image:

    ```bash
    adb root
    adb shell "dd if=/dev/block/bootdevice/by-name/boot of=/sdcard/boot.img"
    ```

- Run the Magisk app, patch the boot image, reboot to bootloader and flash it.

**Remember not to use both KernelSU-Next and Magisk at the same time!!!**
