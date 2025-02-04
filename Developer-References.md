## Ubuntu References

### Boot Ubuntu ISO off SSD

Ubuntu can boot ISO off SSD so USB boot drive is no longer required. Ubuntu provides more detailed [instructions](https://help.ubuntu.com/community/Grub2/ISOBoot#Installing_Ubuntu_from_a_Menuentry_Boot). Here we give a short version of it starting with a new SSD.

Once booted from an USB boot (aka "Try Ubuntu"), we can prepare the new SSD for ISO booting.

```bash
# This lists the block devices, the NVMe SSD has NAME column as something like nvme0n1, with TYPE column as 'disk'
$ lsblk
# We assume the NVMe SSD device is nvme0n1 from here on, replace as needed if yours is different
$ sudo cfdisk /dev/nvme0n1
# Use cfdisk to partition the new SSD, choose 'gpt' partition table type when prompted
# Create a partition (60G recommended for future expansion) for the ISO(s) and boot, type 'Linux filesystem', label 'Noble-Numbat-ISO'
# Create a partition (1G recommended) for EFI, type 'EFI System', label 'EFI'
# Perform 'Write' and then 'Quit' cfdisk
```

Next the Disks App can be used to format the partitions. Format the ISO partition as EXT4 and EFI partition as FAT. Then mount the two partitions in Disks App.

```bash
# Partition 'Noble-Numbat-ISO' is now mounted at '/media/ubuntu/Noble-Numbat-ISO'
# Partition 'EFI' is now mounted at '/media/ubuntu/EFI'
# Download or copy the Ubuntu ISO(s) to the ISO partition
$ sudo mkdir /media/ubuntu/Noble-Numbat-ISO/boot
$ ls -l /media/ubuntu/Noble-Numbat-ISO
total 5971376
-r--r--r-- 1 ubuntu ubuntu        299 Jul 29 15:35 SHA256SUMS0
-r--r--r-- 1 ubuntu ubuntu        833 Jul 29 15:35 SHA256SUMS0.gpg
drwxr-xr-x 3 root   root         4096 Jul 30 00:39 boot
drwx------ 2 root   root        16384 Jul 29 15:34 lost+found
-r--r--r-- 1 ubuntu ubuntu 6114656256 Jul 29 16:10 ubuntu-24.04-desktop-amd64.iso

# Verify the integrity of the ISO(s)
$ openssl dgst -sha256 /media/ubuntu/Noble-Numbat-ISO/ubuntu-24.04-desktop-amd64.iso 
SHA2-256(/media/ubuntu/Noble-Numbat-ISO/ubuntu-24.04-desktop-amd64.iso)= 81fae9cc21e2b1e3a9a4526c7dad3131b668e346c580702235ad4d02645d9455
```

```bash
# Install Grub2 to the SSD
$ sudo grub-install /dev/nvme0n1 --skip-fs-probe --boot-directory=/media/ubuntu/Noble-Numbat-ISO/boot --efi-directory=/media/ubuntu/EFI
```

Now Grub is installed we can restart (remove the USB drive) and boot into the grub terminal off the SSD.

```sh
# Display partitions known to GRUB
ls
# Display contents of the / folder of partition
ls (hd0,gpt1)/
# Mount ISO
set isofile="/ubuntu-24.04-desktop-amd64.iso"
loopback loop (hd0,gpt1)$isofile
ls (loop)/

# May need to remove TPM
rmmod tpm

linux (loop)/casper/vmlinuz boot=casper iso-scan/filename=$isofile noprompt noeject
initrd (loop)/casper/initrd

# Now ready to boot ISO from the SSD!
boot
```

## New Intelligence

### Running AI Models (Experimental)

Yes you can run some AI models on Primea Mini PC's!

```sh
# Install ollama
# There is no need to manually install ROCm for AMD APU
# ollama will auto install ROCm
curl -fsSL https://ollama.com/install.sh | sh

# Download model, e.g. deepseek r1
ollama pull deepseek-r1

# Install rocm-smi for GPU monitoring
sudo apt install rocm-smi ttyplot
```

Here is a simple script for monitoring GPU utilization:

```sh
# monitor.sh
while true; do
  rocm-smi --showuse | grep "GPU use" |grep -Eo '[0-9]{1,3}$'
  sleep 1
done
```

Monitor GPU utilization with real time plot:
```sh
bash monitor.sh |ttyplot -t "GPU utilization" -u "%"
```

## Favorite Hardwares

### Zotac ZBOX Magnus EN1060(K)/EN1070(K)

One of the most modular and serviceable mini PC's ever designed, the [ZBOX Magnus](https://www.zotac.com/us/product/mini_pcs/magnus-en1070k) runs with an Intel desktop 35W CPU and an nVidia pascal [MXM card](https://forums.tomsguide.com/threads/successful-mxm-gpu-upgraded-laptops.418038/post-1791811). It can be updated to a max of 2x16GB RAM and 2x SATA SSD.

![Zotac's MXM pascal for ZBOX Magnus](https://www.funkykit.com/wp-content/uploads/2016/11/IMG_0055.jpg)

Zotac's MXM pascal GPU, photo courtesy of [FunkyKit, 10 NOV 2016](https://www.funkykit.com/articles/featured/preview-zotac-zbox-magnus-en1070-gaming-mini-pc/)
 
Ubuntu installs with some [caveats](https://askubuntu.com/questions/1005802/installation-problem-zotac-zbox-en1060). The `nomodeset` boot option needs to be edited in when booting the live USB drive (type `e` at the grub booting options to edit the boot command). Make sure wired Internet is connected and tick the `install third-party software for graphics and Wi-Fi hardware` option during the interactive setup dialogs.

![Install nVidia drivers during installation](https://selftuts.in/wp-content/uploads/2024/04/image-115.png)

Proprietary software installation option of Ubuntu 24.04 Noble Numbat, screenshot courtesy of [SelfTuts, 30 APR 2024](https://selftuts.in/install-ubuntu-24-on-virtualbox/)

After installation and booting into SSD, only the cuda toolkit is needed for Primecoin mining to work on the pascal GPU.

```bash
# Prerequisite for Primecoin mining
sudo apt install nvidia-cuda-toolkit -y
nvcc --version
```