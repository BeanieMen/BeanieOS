# BeanieOS

BeanieOS is a hobby operating system with a rust kernel (yes we are ALL on the rust hype train because it so so much better). started this project by following [phillip](https://os.phil-opp.com/async-await/) and his amazing tutorial and then branched out. we have a website for this project under the docs folder

We wanna make it easier for future rust devs to make an os. there arent that many good tutorials and resources are lacking if you cant piece together the [osdev wiki](https://wiki.osdev.org/)

The docs + guide + download website will guide users on how to start on osdev and build on this os itself or they can just use an iso and run it (will make one after this is in a usable state)

We currently have a functioning kernel, interrupt handling, memory management, a basic process system, and a command-line shell. Its non-VESA graphical framebuffer and FAT32 filesystem with read/write support are also implemented.

Development is ongoing, with work focused on process system standardization, filesystem reliability, shell functionality, userspace, and hardware support.

# Website 
[Visit the BeanieOS website](https://beanie-os.vercel.app/)

# Releases
[View available releases](https://github.com/BeanieMen/BeanieOS/releases)

# Demo
<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/ebbefe71-3864-4fa5-b296-5402ee7dad83" />

<img width="2880" height="1800" alt="image" src="https://cdn.hackclub.com/01a0e5f6-27a4-76de-b3a3-b6c8b90f4841/WhatsApp%20Image%202026-09-28%20at%2006.06.57.jpeg" />

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/ebbefe71-3864-4fa5-b296-5402ee7dad83" />

# Agenda
we have finally gotten user programs working on this god forsaken kernel.
next on the agenda is getting musl lib c programs compiled on my linux machine to run also here. i dont wanna use my hacky userspace libc definition. then its gonna be implementing unix stuff

# Features
The features/things for this operating system that will be implemented are

- multithreading (not started)
- interrupts (done)
- bootloader (done)
- fs + vfs (done)
- networking (not started)
- a website (wip under docs)
- security switching (done)
- syscalls (wip)
- display output (we do get a proper display but standardization is required. wip)
- memory management (mostly done in the knowledge i know of)
- asynchrnous execution (done, base step for multithreading)
- MADT support via ACPI

ill add more features as i get to know about them from learning and pranjal will make everything related to ui for this operating system. (we are gonna ship this with so many custom apps this project is gonna be goated ash)

# Instructions

BeanieOS boots with UEFI, so QEMU needs OVMF firmware. Two ways to run it: a prebuilt release image with no clone (tested path, below), or build from source with `make run`.

## Run the release image (no clone, no build)

Tested on Ubuntu 22.04 with QEMU 6.2 and the distro `ovmf` package. The release image booted to the BeanieOS shell prompt.

```
# 1. install QEMU and the OVMF firmware (Debian / Ubuntu)
sudo apt install qemu-system-x86 ovmf

# 2. in an empty folder, get the image and a writable copy of the firmware variables
mkdir beanieos-run && cd beanieos-run
curl -LO https://github.com/BeanieMen/BeanieOS/releases/latest/download/beanieos.img
cp /usr/share/OVMF/OVMF_VARS_4M.fd .

# 3. run it
qemu-system-x86_64 \
	-machine q35 \
	-drive if=pflash,format=raw,readonly=on,file=/usr/share/OVMF/OVMF_CODE_4M.fd \
	-drive if=pflash,format=raw,file=OVMF_VARS_4M.fd \
	-drive format=raw,file=beanieos.img \
	-m 512 \
	-serial stdio \
	-display sdl
```

Notes:
- `-machine q35` is required. On QEMU's default machine the kernel boots but logs `storage: no disk attached` and never reaches the shell.
- Without KVM, boot takes a minute or two. On Linux add `-enable-kvm -cpu host` if `/dev/kvm` is writable. If `-display sdl` is not available in your QEMU build, use `-display gtk`.
- On other distros install `qemu-system-x86_64` (Fedora `qemu-system-x86`, Arch `qemu-system-x86`, macOS `brew install qemu`) and the `edk2-ovmf` / `ovmf` package, then point the two `file=` paths at its `OVMF_CODE` and `OVMF_VARS` files (usually under `/usr/share/OVMF/` or `/usr/share/edk2/`). Only the Ubuntu files above were tested.
- The repo also commits `OVMF_CODE.4m.fd` and `OVMF_VARS.4m.fd` in its root, and `make run` uses them. Using them with the release image under a very old QEMU (6.2) was not tested and did not initialise the display there, so on old QEMU prefer the distro firmware.

## Build from source and run

```
git clone https://github.com/BeanieMen/BeanieOS.git
cd BeanieOS
make # sets up everything required
make run # builds an image with separate esp and runs the image with qemu
```

`make run` uses the OVMF files in the repo root and the image `out/beanieos.img` (not a `beanieos.img` in the repo root). Building needs `cargo +nightly` (this project ONLY works with the nightly toolchain, `rust-toolchain.toml` pins it) and it might ask for installing toolchains.

# Contributors

## BeanieMan: Infra + OS 

BeanieMan is handling the os dev parts 

## Pranjal: UI/UX + Art

Pranjal is handling everything related to art, frontend and writing the docs.


we both are going out of our comfort zones to learn something new so i hope thirdspace helps us in this journey
