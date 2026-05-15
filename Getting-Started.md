# Getting Started

## Prerequisites

You need a cross-compiler targeting `i686-elf` and QEMU for testing.

### macOS

```bash
brew install i686-elf-gcc nasm qemu
```

### Ubuntu / Debian

```bash
# System packages
apt install build-essential nasm qemu-system-x86

# i686-elf-gcc — either build from source or download a prebuilt toolchain:
# https://github.com/lordmilko/i686-elf-tools/releases
```

## Build

```bash
git clone https://github.com/Distendo/minios.git
cd minios
make
```

This produces `minios.bin` — a Multiboot-compliant kernel image.

## Run

### Direct boot (recommended)

```bash
qemu-system-i386 -kernel minios.bin -m 64 -vga std -nic user,model=rtl8139
```

### With a disk image (persistent filesystem)

```bash
# Create a 64 MB disk image
dd if=/dev/zero of=disk.img bs=1M count=64

qemu-system-i386 -kernel minios.bin -m 64 -vga std \
  -nic user,model=rtl8139 \
  -drive file=disk.img,format=raw,if=ide
```

### Boot from ISO (via GRUB)

```bash
mkdir -p iso/boot/grub
cp minios.bin iso/boot/
cat > iso/boot/grub/grub.cfg << 'EOF'
menuentry "minios" {
    multiboot /boot/minios.bin
}
EOF
grub-mkrescue -o minios.iso iso
qemu-system-i386 -cdrom minios.iso -m 64 -vga std
```

## First Boot

When minios starts you'll see:

1. **Boot animation** (if enabled in settings) — a pulsing square with the minios name
2. **GUI desktop** — a blue desktop with checkerboard pattern, taskbar at the bottom, and a terminal window open
3. **Shell prompt** — `$` in the terminal, ready for commands

Try typing `help` and pressing Enter to see all available commands.

## Networking

The system auto-detects the RTL8139 NIC on QEMU's `-nic user,model=rtl8139` and runs an HTTP GET test against the host on `10.0.2.2:8080` during the GUI main loop.

## Text Mode Fallback

If VBE framebuffer isn't available, minios falls back to VGA text mode (80×25). The shell still works with all commands, but without the GUI.