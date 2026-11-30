---
layout: post
title: "Boot Process: From the start Button the Desktop Environment"
date: 2026-11-30
categories: Low-Level
---

##### Disclaimer

This mainly focused on how Linux boots, with open source software as far as possible.
It mainly focuses on x86_64, with small additions what differs on arm.
As far as I am aware the boot process is really similar between these two.

My naming convention is the same as on my system, coreboot's :
Power-on → CPU reset vector → coreboot bootblock → optional verstage
→ romstage → postcar → ramstage → edk2 (TianoCore) UEFI payload
→ UEFI boot manager → UKI → Linux kernel
UBOOT or others use different names for the exact same process:
ROM code → SPL → TPL → kernel

##### Skills/Tools needed

You need some basic understanding of Linux.
Best case: You have some kind of coreboot distribution
installed (libreboot, Mrchrombox, Heads, Skulls, Dasharo) .

It is beneficial if you have a Linux device on hand,
so you could theoretically lookup what happens on your device.
I personally have tested it on a Chromebook with coreboot;
using the Tianocore Edk2 payload, UKI and Artix Linux.

## Boot Process 0.5 - ROM code

When the power button is pressed, the system’s power circuitry brings
the hardware up. The CPU starts at its reset vector
and follows the platform’s boot process. On many PC's,
firmware is stored in a SPI NOR flash chip. This chip contains the ROM code,
the UEFi-Firmware and persistent UEFI variables called NVRAM.
The firmware initializes hardware and selects a bootloader or OS loader,
which then loads the kernel.

##### Test-it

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

The first code which start's is the ROM code (also called BOOT ROM),
which is proprietary and immutable. It load's the Bootblock into the SRAM.

## Boot Process 1 - UEFI

This whole process is called the SEC(Security Phase):
// TODO:

|  process  |      what it does       |
| :-------: | :---------------------: |
| Bootblock |      cache as ram       |
| verstage  |        optional         |
| romstage  |        init DRAM        |
|  postcar  | tears down cache as ram |
| ramstafe  |          main           |

##### Test-it

You can see which stages are happening via the
coreboot-utils, you can do a lot with does coreboot-utils,
you can experiment and see all those bootstages and how long
it takes to get to the payload jump, for me it is 1.34s :).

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
```

After that the UEFi gets initialized.

## Boot prosess 2 - Kernel start
