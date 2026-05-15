# Architecture

```
┌─────────────────────────────────┐
│        GUI Window Manager        │
│  (gui.c) — 9 apps, taskbar, DnD │
├─────────────────────────────────┤
│      Shell + 40+ Commands        │
│  (kernel.c) — history, tab comp  │
├─────────────────────────────────┤
│      Language Runtimes            │
│  Python · TinyCC · Assembler     │
├─────────────────────────────────┤
│         TCP/IP Stack              │
│  ARP · IP · TCP · DNS · HTTP     │
├─────────────────────────────────┤
│       RTL8139 NIC Driver          │
│  PCI discovery, ring-buffer DMA  │
├─────────────────────────────────┤
│      In-Memory Filesystem         │
│  64 files · 4 KB each · 64 KB    │
├─────────────────────────────────┤
│        Hardware Drivers           │
│  VGA · Framebuffer · Keyboard    │
│  Mouse · RTC · Serial · PCI      │
├─────────────────────────────────┤
│       x86 Protected Mode          │
│  Multiboot · IDT · Port I/O      │
└─────────────────────────────────┘
```

## Layer Details

### x86 Protected Mode (`boot.asm`, `ports.h`)
- Multiboot header for GRUB/QEMU `-kernel` boot
- 32-bit protected mode entry
- GDT, IDT (basic), port I/O via `inb`/`outb`

### Hardware Drivers

| Driver | File | Description |
|--------|------|-------------|
| VGA | `vga.c` | 80×25 text mode, color entries, hardware cursor |
| Framebuffer | `framebuffer.c` | VESA VBE 800×600×32, putpixel, fill rect, draw char |
| Keyboard | `keyboard.c` | PS/2 scancode set 1, Shift/Caps, E0-prefix keys |
| Mouse | `mouse.c` | PS/2 mouse, 3-button, relative movement |
| Serial | `serial.c` | COM1 output for debug logging |
| RTC | `rtc.c` | CMOS RTC for date/time |
| PCI | `rtl8139.c` | PCI bus scanning for RTL8139 |

### Filesystem (`fs.c`)
- Simple in-memory flat filesystem
- 64 files maximum, 32-char filenames, 4 KB per file
- 64 KB total storage pool
- Operations: create, delete, rename, read, write, list, exists

### TCP/IP Stack (`net.c`)
- Custom stack, no libc networking
- ARP: resolve IP → MAC
- IP: packet send/receive with checksum
- TCP: SYN/SYN-ACK/ACK handshake, sequence/ack tracking, data transfer
- DNS: resolve hostnames via UDP
- HTTP: GET requests over TCP
- Polling-based with `io_wait()` to yield to QEMU's event loop

### GUI (`gui.c`)
- Multi-window compositor with z-ordering
- Drag, resize, minimize, close
- Taskbar with live clock and window list
- Apps menu with 9 entries
- Terminal emulator with scrollback (100 rows × 80 cols)
- File drag & drop
- Cursor with 3 styles (cross, arrow, hand)

### Shell (`kernel.c`)
- 40+ built-in commands
- Command history (16 entries, up/down arrows)
- Mid-line editing (left/right, Home, End, Delete)
- Tab completion (commands + files)
- Both GUI terminal and text mode support

### GLES Renderer (`gles.c`)
- Software-implemented subset of OpenGL ES
- Points, lines (Bresenham), triangles (scanline fill)
- Used by Pixel DE for 3D cube rendering

### Pixel DE (`de_pixel.c`)
- Full-screen desktop environment
- Gradient background, starfield, rotating 3D cube
- RTC clock display, mouse cursor
- Accessible via Settings → Desktop Env → Pixel DE

