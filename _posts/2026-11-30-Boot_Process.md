---
layout: post
title: "Boot Process: From the start Button to the Init-Manager"
date: 2026-11-30
categories: Low-Level
---

##### Disclaimer

This mainly focused on how Linux boots, with open source software as far as possible.
It mainly focuses on x86_64, with small( not all) additions what differs on arm.

My naming convention is the same as on my system, coreboot's :
Power-on → CPU reset vector → coreboot bootblock → optional verstage
→ romstage → postcar → ramstage → edk2 (TianoCore) UEFI payload
→ UEFI boot manager → UKI → Linux kernel
UBOOT or others use different names for the exact same process:
ROM code → SPL → TPL → kernel

##### Skills/Tools needed

You need some basic understanding of Linux.
Best case: You have some kind of coreboot distribution
installed (libreboot, MrChromebox, Heads, Skulls, Dasharo) .

It is beneficial if you have a Linux device on hand,
so you could theoretically lookup what happens on your device.
I personally have tested it on a Chromebook with coreboot;
using the Tianocore Edk2 payload, UKI and Artix Linux.

## Boot Process 0.5

When the power button is pressed, the system’s power circuitry brings
the hardware up. The CPU starts at its reset vector
and follows the platform’s boot process. On many PC's,
firmware is stored in a SPI NOR flash chip.
x86: Reset-vector (0xFFFFFFF0)points to the memory mapped SPI-Flash,
there the firmware image is stored(you also can call it rom code casually).
There the first instruction is usually a tiny jump in the rest of the firmware
Arm: SoC-Boot-ROM loads SPL in SRAMT
The UEFi-Firmware and persistent UEFI variables called NVRAM.
The firmware initializes hardware and selects a bootloader or OS loader,
which then loads the kernel.

---

After Linux has booted, its MTD(memory technology device) may expose
supported raw flash devices or partitions under /dev/mtdX.

```bash
doas pacman -S mtd-utils # install mtd-utils mtd
mtdinfo # here you can see exposed mtd devices if your system supports it
Count of MTD devices:           2
Present MTD devices:            mtd0, mtd1
Sysfs interface supported:      yes
> mtdinfo /dev/mtd0
mtd0
Name:                           intel-spi
Type:                           nor
Eraseblock size:                4096 bytes, 4.0 KiB
Amount of eraseblocks:          4096 (16777216 bytes, 16.0 MiB)
Minimum input/output unit size: 1 byte
Sub-page size:                  1 byte
Character device major/minor:   90:0
Bad blocks are allowed:         false
Device is writable:             true
```

---

The first code which starts is the ROM code (also called BOOT ROM),
which is proprietary and immutable. It loads the Bootblock into the SRAM.

## Boot Process 1 - UEFI

|  process  |                         what it does                          |
| :-------: | :-----------------------------------------------------------: |
| Bootblock |             cache as ram(CAR): set stack pointer,             |
|           |                     clear memory for BSS                      |
| verstage  | root-of-trust verifications, optional, (e.g not on my system) |
| romstage  |              Train memory controller, init DRAM,              |
|           |                    load following in DRAM                     |
|  postcar  |         tears down CAR, loads the ramstage from DRAM          |
| ramstage  |                             main:                             |
|           |        pci device init, on-chip device init, tpm init,        |
|           |               graphics init(optional), cpu init               |

### x86-specific in ramstage

- setting up SMM
- building ACPI table and other handoff tables

---

You can see which stages are happening via the
coreboot-utils. Experiment, you can see all those bootstages,
e.g how long it takes to the payload jump, for me it is 1.34s :).

```bash
> doas cbmem -l
CBMEM table of contents:
    NAME                  ID        START     LENGTH
 0. ROMSTG STCK           90357ac4  7affe680  000000a8
 1. FSPM VERSION          56505346  7affe760  00000004
 2. SMM COMBUFFER         53534d32  7aa2a000  00010000
 3. REFCODE               04efc0de  7aa4a000  0002b000
 4. MEM INFO              494d454d  7abda000  000010c8
 5. AFTER CAR             c4787a93  7abcc000  0000e000
 6. TIME STAMP            54494d45  7abdc000  00000910
 7. VPD                   56504420  7affea60  0000016b
 8. ROMSTAGE              47545352  7affe740  00000004
 9. CONSOLE               434f4e53  7abde000  00020000
10. TPM2 TCGLOG           54504d32  7a9ea000  00010000
11. SMBIOS                534d4254  7a9e2000  00008000
12. RO MCACHE             524d5346  7abdd000  00000584
13. RAMSTAGE              9a357a9e  7aa75000  00157000
14. COREBOOT              43425442  7aa1e000  00008000
15. ACPI                  41435049  7a9fa000  00024000
16. SMM BACKUP            07e9acee  7aa3a000  00010000
17. FSP MEMORY            46535052  7abfe000  00400000
18. IGD OPREGION          4f444749  7aa26000  00003a00
19. FMAP                  464d4150  7affe7c0  00000284
20. ACPI GNVS             474e5653  7affe640  00000030
21. POWER STATE           50535454  7affe780  00000040
22. FSP RUNTIME           52505346  7affebe0  00000004
# try e.g cbmem -t etc.
```

---

After that the ramstage hands control to the payload.
The Driver Execution Environment (DXE) inside the payload in coreboot the DXE IPL
acts as a PEI-to-DXE handoff component. It Also initializes UEFI SMM/MM components.

### arm/Risc-V-specific

In The DXE the compiled device tree blobs .dtb are getting loaded.
They are comparable to the ACPI table in x86, but the device tree source .dts
get pre compiled before from a device tree compiler.

## Boot process 2 - Kernel start

The Boot Device Selection (BDS) reads the bootorder (NVRAM variable) and
loads UKI PE into ram from the ESP.

```bash
> doas efibootmgr
BootCurrent: 0004 # you can see I boot the Artix UKI HD
Timeout: 1 seconds
BootOrder: 0004,0001,0002,0000
Boot0000* Enter Setup FvVol(8063c21a-8e58-4576-95ce-089e87975d23)/FvFile(462caa21-7614-4503-836e-8ab6f4662331)
Boot0001* Internal eMMC PciRoot(0x0)/Pci(0x1c,0x0)/eMMC(0)/Ctrl(0x0){auto_created_boot_option}
Boot0002* UEFI Shell FvVol(8063c21a-8e58-4576-95ce-089e87975d23)/FvFile(7c04a583-9e3e-4f1c-ad65-e05268d0b4d1)
Boot0004* Artix UKI HD(1,GPT,9107c7a1-e65e-43ab-b296-c2d537d0cce6,0x800,0x1dd000)/\EFI\Linux\arch-linux.efi
Boot0005* BOOTX64.EFI PciRoot(0x0)/Pci(0x15,0x0)/USB(2,0)/HD(2,MBR,0xcca90ca9,0x1df0000,0x10000)/\EFI\BOOT\BOOTX64.EFI
Boot0006* BOOTX64.EFI PciRoot(0x0)/Pci(0x15,0x0)/USB(2,0)/HD(2,MBR,0xcca90ca9,0x1df0000,0x10000)/\EFI\BOOT\BOOTX64.EFI

```

It then gives control to unified kernel image (UKI).

---

### UKI

It is a PE image - firmware can execute it directly.

Consists of:
EFI boot stub; Linux kernel; initrd; kernel command line arguments;
os-release data; spash image; device tree(.dtb)

#### definitely needed for booting from a UKI

- Kernel (.linux)
- Initrd (.initrd)
  required for things like LUKS and RAID encryption, as well as for flexibility
- Kernel command line (.cmdline) tells which is the root file system
  (root=UUID= ....) ( could be optional systemd's initrd)
- EFI boot stub: appends the sections into a UEFI executable

#### .linux section explained

Else known as vmlinux, it is a bzimage, which is a compressed
kernel image with additional setup code, its entry point is
drivers/firmware/efi/libstub, and it is a valid PE/COFF file

- setup Header
  ↳(in arch/x86/boot)
- setup code
- compressed payload,decompressor vmlinux (unpacked ELF)
  ↳(arch/x86/boot/compressed)

---

|  #  |                      what happens                      | who runs it  |
| :-: | :----------------------------------------------------: | :----------- |
|  1  |      startImage(), UKI's embedded EFI stub starts      | EFI stub     |
|  2  |        stub reads .cmdline(+ addons), measures         | EFI stub     |
|     |         uki-parts in tpm pcr 11, loads .initrd         |              |
|  3  |           The stub builds boot_params, calls           | libstub      |
|     |    GetMemoryMap() and then ExitBootServices() Stub     |              |
|  4  |        Control enters the compressed kernel in         | kernel       |
|     |          arch/x86/boot/compressed/head_64.S,           | decompressor |
|     |               which decompresses vmlinux               |              |
|  5  |            Execution jumps to startup_64 in            | Kernel       |
|     |    arch/x86/kernel/head_64.S, x86_64_start_kernel()    |              |
|     | and start_kernel() in init/main.c: MMU, SMP, ACPI, PCI |              |
|  6  |         rest_init() → kernel_init(): initcalls         | Kernel       |
|     |  populate_rootfs() unpacks the initramfs into rootfs   |              |
|  7  | The kernel exec's /init from the initramfs, it mounts  | initramfs    |
|     |      the real root and switches into it Initramfs      | -Init        |
|  8  | /sbin/init (runit) as PID 1 starts from the real root  | init manager |

```bash
# TODO: add context
> doas tpm2_pcrread 11
```

Once The Kernel takes over(stage 4), you can run dmesg to inspect.

jmp transfer control.
UEFI runtime service survives ExitBootServices(), it
stays on /sys/firmware/efi/ or efivarfs
You can change or inspect NVRAM variables:

```bash
> efivar --list
8be4df61-93ca-11d2-aa0d-00e098032b8c-BootOrder
eb704011-1402-11d3-8e77-00a0c969723b-MTC
8be4df61-93ca-11d2-aa0d-00e098032b8c-Boot0005
8be4df61-93ca-11d2-aa0d-00e098032b8c-Boot0006
8be4df61-93ca-11d2-aa0d-00e098032b8c-Timeout
8be4df61-93ca-11d2-aa0d-00e098032b8c-Boot0001
.
.
.
```

And we are done :)
