# SuperH

## Landisk

- CF/HD disk imagebuilder - https://github.com/fifteenhex/landiskfuntime
- Get u-boot working
  - Works, both LANDISK versions
- Fix all the existing kernel bugs
  - Borken IDE (partially merged, kconfig change pending)
    - v1 https://lore.kernel.org/lkml/20261017041419.311921-1-daniel@0x0f.com/
    - v2 https://lore.kernel.org/lkml/20261025034410.808796-1-daniel@0x0f.com/
   
## SH3 thingy ma doodle
- Get u-boot working (sorta done)
- Get linux booting (done)

## Recreate SuperH5 (Boots SH5 linux + SH4 debian)
- https://github.com/fifteenhex/superh5re

# Mstar stuff

## Reverse engineering
- msc313e etc camera pipeline, in progress, claude RE'd/modelled it in QEMU
- ssd202d h246 decoder

## Mainline

- Rework usb to use the new fotg210 support on top of the standard ehci
  
## Miyoo

# M68K stuff

## General

- 060 PCR cpu info (done)
  - v1 - https://lore.kernel.org/linux-m68k/20261119123558.2108296-1-daniel@0x0f.com/T/#t
 
- GCC16 syscall register f'ing upping (done)
  - v1 - https://lore.kernel.org/linux-m68k/8d2febd9-3912-410d-898c-16500d2692a1@app.fastmail.com/T/#m4bc83c8fffbf5a4020541c1678bad1c4c53e9aec
  - v2 - https://lore.kernel.org/linux-m68k/20261125014737.2421722-1-daniel@0x0f.com/T/#u
 
- GCC16 060 fpu fup
  - https://github.com/fifteenhex/buildroot/tree/intern-m68k-toolchain-20261128
 
- Borked DMA (done)
  - https://lore.kernel.org/linux-m68k/20261203235521.2914377-1-daniel@0x0f.com/T/#u
  
## Amiga
- Clean up, resend mediator
  - RFC https://lore.kernel.org/all/20251007092313.755856-1-daniel@thingy.jp/

- Test PCI bounce buffer on A4000 (working)
- Test Geforce 6200 "everything is VRAM" on A4000 (working)

- Get mah boi claude to whip a module to boot the sonnet g3 card and load linux onto it. (done)
  - https://github.com/fifteenhex/sonnetd
  - https://github.com/fifteenhex/sonnetfw
  
- nommu linux on amiga.

- Fix the mouse buttons
  - https://lore.kernel.org/linux-m68k/awXVMoykw0uYsIsO@google.com/T/#t (Done)
 
- Fix the keyboard mapping

- AmigaOS userspace emulation :DDDDD
  - binfmt for Amiga hunk binaries - https://github.com/fifteenhex/amigafmt
  - workbench workalike - https://github.com/fifteenhex/wbde.git
 
- Get another serial cable that works with the Amiga, fix the second A4000

### amibootng (https://github.com/fifteenhex/amibootng)

- Finish up "amibootng" so Amiga linux testing is less painful (done)
  - Test current version on the A4000 (done)
- Make it look cool (done)

## MAC
- Finish up bootable u-boot CD/HD image thing.
  - https://github.com/fifteenhex/u-boot/tree/oldmac-spl
  - Get nubus ethernet cards to work
- RE radius graphics card, see if we can make mac fb less awful
  - Started, https://github.com/fifteenhex/macgfxre

## MVME147
- Write new u-boot SPL with autoboot to EPROMs

## MVME other

- Send the mvme ethernet fixes (done)
  - v1 https://lore.kernel.org/lkml/20261025024514.802862-1-daniel@0x0f.com/

## E17
- Get new u-boot to boot. (Partially done, claude fixed the uart issues?)
  - wip: https://github.com/fifteenhex/u-boot/tree/e17
- Get linux to boot (Done, this uart SUUUUCKS)
- Add SMP support (DONE! BOOM!)
```
e17:/# cat /proc/interrupts 
            CPU0       CPU1       
   4:          0      21640  auto            vicclock-cpu1
   6:          0        218  auto            ipi-mailbox
   8:        286          0  user        8  ipi-icms
  10:      21487          0  user       10  vicclock-cpu0
 200:         54          0  VIC068A    19  ttyS
 201:          0          0  VIC068A    16  ttyS-rxexc
 202:      11933          0  VIC068A     4  e17-frame
 203:        647          0  VIC068A     7  eth0
 204:          0          0  VIC068A     1  e17-kbd
 ERR:          0
e17:/# cat /proc/cpuinfo 
processor       : 0
CPU:            68040
MMU:            68040
FPU:            68040
Clocking:       31.8MHz
BogoMips:       21.24
Calibration:    106240 loops
processor       : 1
CPU:            68040
MMU:            68040
FPU:            68040
Clocking:       31.8MHz
BogoMips:       21.24
Calibration:    106240 loops
e17:/#
```
- Create cool megademo

## Clie

68000 nommu port :D

## SORD (https://github.com/fifteenhex/sordplay)

## u-boot virt
- Clean up virt booting series, resend



# OF
- resend of/address: Drop ISA parts when !CONFIG_ISA (rebased: intern-of-address-isa-20261024)
  - v1 https://lore.kernel.org/lkml/20260626171906.476688-1-daniel@thingy.jp/

# nolibc
- send dirfd() (done)
  - v1 https://lore.kernel.org/lkml/20260828112204.104111-1-daniel@thingy.jp/
  - v2 https://lore.kernel.org/lkml/20261007052914.888956-1-daniel@thingy.jp/
  - v3 https://lore.kernel.org/lkml/20261031043000.145709-1-daniel@thingy.jp/
- send sendfile() series (done)
  - v1 https://lore.kernel.org/lkml/20260828103205.384589-1-daniel@thingy.jp/
- rework, send static pie series.
- rework, send fallocate() (done)
  - v4 https://lore.kernel.org/lkml/20260507090353.356764-1-daniel@thingy.jp/
  - v5
  - v6
- rework, send statfs()
  - v4 (part of fallocate series) https://lore.kernel.org/lkml/20260507090353.356764-3-daniel@thingy.jp/
- rework, send sh _start_c far call fix (try the .text.sorted linker section approach)
  - v1 https://lore.kernel.org/lkml/20261022100159.525910-1-daniel@0x0f.com/

# romjak (https://github.com/fifteenhex/romjak)

- Fix it so it can split the roms for MVME147

# tdfx

- Finish up the verified QEMU model - WIP, claude is using the card directly now.

# mesa BE fixes

- clanker cleaned nvidia fixes + clanker radeon fixes: https://github.com/fifteenhex/mesa/commits/intern-g5-gpu-bigendian-20261113/

# Misc old computers

- Fix Sun LX.
  - Needs PSU replacement
 
## Recreate old computers in FPGA

### Chip recreations

- [retrochips](https://github.com/fifteenhex/retrochips)

# lab equipment

## Ye olde LA

- Get claude to RE windows driver for the logic analyzer. Write linux version

## Yokogawa scope

- Get claude to RE the USB remote protocol, wire into sigrok/pulseview

## PSUs

- Fix up remote controller python widget, add support for 6611C
  - https://github.com/fifteenhex/e364xa-remotecontrol.git

# Misc FPGA

- Modern skeleton project for Ebaz4205
  - Use to make SD card emulator... *working*
- AS02MC04


# xradio

- Get claude to take the FW apart and see if it can make the driver less crap
  - https://github.com/fifteenhex/xradio/pull/30

# smol-verse

smol<something> are nolibc based tools that are meant to allow me (or maybe even you!) to build things on top of linux quickly, without using a lot of memory etc.
claude loves these as it can throw together crap into an initramfs and boot it on a target.

## [smolutils](https://github.com/fifteenhex/smolutils.git)
  - Add memfd + futex IPC primitive
  - Change calls to resolv to pass an open memfd instead of on the command line?

## [smolbus](https://github.com/fifteenhex/smolbus.git)
## [smolmqtt](https://github.com/fifteenhex/smolmqtt.git)
## [smolwebui](https://github.com/fifteenhex/smolwebui.git)
## [smolstub](https://github.com/fifteenhex/smolstub.git)
## [smoltls](https://github.com/fifteenhex/smoltls.git)
## [smolinput](https://github.com/fifteenhex/smolinput.git)
## [smolalsa](https://github.com/fifteenhex/smolalsa.git)
## [smoldrm](https://github.com/fifteenhex/smoldrm.git)
### [smol2d](https://github.com/fifteenhex/smol2d.git)
### [smolgpu](https://github.com/fifteenhex/smolgpu.git)

# PowerPC

## G5 fixing upping

- i2c left open, hell breaking loose issue
  - v1 https://lore.kernel.org/lkml/20261030232418.1145779-1-daniel@0x0f.com/
 
# Clanking for a better world

## Make old board clanking more automated:

### [Crumpet debug tool](https://github.com/fifteenhex/crumpet)

- Basic version (done)
- Use to auto-clank the MC68VZ328 board

## Automated configuration of the test environment

- A tool for the serial console host boxes to pull their configuration via MQTT,

# Outsource my brain to GPUs

https://github.com/fifteenhex/skillz-that-don-t-pay-the-bills
