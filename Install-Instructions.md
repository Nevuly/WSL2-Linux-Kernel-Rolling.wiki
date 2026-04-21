# Install Instructions

## 1. Kernel Image
> [!NOTE]
> You have to restart your WSL2 system using `wsl --shutdown` after install or update kernel.

### 1-1. Manual Installation
1. Download kernel image from [releases page][releases-page].
2. Place it to somewhere appropriate. (e.g. `D:\WSL2\Kernel\bzImage-x86_64`)
3. Save the `.wslconfig` in current user's home directory with following content:

```ini
[wsl2]
kernel=the\\path\\to\\bzImage
; e.g.
; kernel=D:\\WSL2\\Kernel\\bzImage-x86_64
;
; Note that all `\` should be escaped with `\\`.
```

4. Restart your WSL2 (`wsl --shutdown`) and check kernel version using `uname -a` in WSL2 terminal.

### 1-2. Install via Scoop
 * [Scoop][scoop-page] is a command-line installer on windows. If you have scoop installed, then you can install this kernel with following commands:

```bash
scoop bucket add frostbite https://github.com/Nevuly/frostbite

# Install normal kernel version
scoop install frostbite/wsl2-rolling-kernel-stable

# Install Real-Time kernel version
scoop install frostbite/wsl2-rolling-kernel-stable-rt
```

 * Scoop will automatically set kernel in `.wslconfig`.

### 1-3. Update Kernel Image
 * If you installed it via Scoop, you can use `scoop update *` in Powershell.
 * If you installed it manually, download it from [releases page][releases-page], and replace it.

## 2. Kernel Addon Package
> [!NOTE]
> Kernel addon package is optional. If you don't need it, just skip this guide.
>
> Addon package continas kernel modules, headers and documents.

> [!NOTE]
> You have to restart your WSL2 system using `wsl --shutdown` after install or update kernel addon package.

> [!WARNING]
> **Addon package only supports VHDX image! You must use WSL2 veresion 2.5.1 or later!**

### 2-1. Manual Installation
1. Download kernel addon package from [releases page][releases-page].
2. Decompress and place it to somewhere appropriate. (e.g. `D:\WSL2\Kernel\bzImage-x86_64-addon.vhdx`)
3. Save the `.wslconfig` in current user's home directory with following content:

```ini
[wsl2]
kernelModules=the\\path\\to\\bzImage-addon.vhdx
; e.g.
; kernelModules=D:\\WSL2\\Kernel\\bzImage-x86_64-addon.vhdx
;
; Note that all `\` should be escaped with `\\`.
```

4. Restart your WSL2 (`wsl --shutdown`) and check directory in `/lib/modules`).

### 2-2. Install via Scoop
 * [Scoop][scoop-page] is a command-line installer on windows. If you have scoop installed, then you can install this kernel addon package with following commands:

```bash
scoop bucket add frostbite https://github.com/Nevuly/frostbite

# Install normal kernel version addon
scoop install frostbite/wsl2-rolling-kernel-stable-addon

# Install Real-Time kernel version addon
scoop install frostbite/wsl2-rolling-kernel-stable-rt-addon
```

 * Scoop will automatically set kernel in `.wslconfig`.

### 2-3. Update Kernel Addon Package
 * If you installed it via Scoop, you can use `scoop update *` in Powershell.
 * If you installed it manually, download it from [releases page][releases-page], decompress and replace it.

## 3. Use `ZFS` module

> [!WARNING]
> To use the `ZFS` module, you must install the kernel addon package first!
>
> For installation instructions, please check section 2.

The `ZFS` module is located at the following path and is disabled by default:

```bash
/lib/modules/$(kernel_version)-WSL2-STABLE+/extra
```

To use it, you can enable it by entering the commands below:

```bash
# Update kernel module dependencies for load ZFS kernel module correctly.
sudo depmod -a

# Probe ZFS SPL driver
sudo modprobe spl

# Probe ZFS driver
sudo modprobe zfs
```

This will work after you have installed the necessary `ZFS` packages in your Linux distributions.

[releases-page]: https://github.com/Nevuly/WSL2-Linux-Kernel-Rolling/releases/latest
[scoop-page]: https://scoop.sh/