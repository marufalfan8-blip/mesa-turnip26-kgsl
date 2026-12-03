# Mesa Turnip 26.3.1 for kgsl (Adreno 618)

ARM64 build of the freedreno Vulkan driver (Turnip) with the `kgsl` KMD and
X11 WSI, intended for Zink on Termux:X11 + Arch Linux ARM chroot.

## Build

GitHub Actions workflow: `.github/workflows/build.yml`
- runner: `ubuntu-24.04-arm`
- Mesa 26.3.1, Vulkan headers 1.4.363
- options: `-Dvulkan-drivers=freedreno -Dfreedreno-kmds=kgsl -Dplatforms=x11`

The workflow uploads `mesa-turnip26-kgsl-arm64.tar.gz` containing:

```
lib/libvulkan_freedreno.so
share/vulkan/icd.d/freedreno_icd.aarch64.json
```

## Install on device (inside Arch chroot)

```sh
mkdir -p /opt/mesa-turnip26
tar -xzf mesa-turnip26-kgsl-arm64.tar.gz -C /opt/mesa-turnip26
export VK_ICD_FILENAMES=/opt/mesa-turnip26/share/vulkan/icd.d/freedreno_icd.aarch64.json
export MESA_LOADER_DRIVER_OVERRIDE=zink
DISPLAY=:0 glmark2-es2
```
