# Discord OS — Gambiarra Labs

A minimalist bootloader that runs **Alpine Linux**, **Windows 98 SE**, and **DOOM (via FreeDOS + FastDoom)** in the browser using `v86`. The Go server serves the application and disk images; emulation runs locally in each browser.

Built for the **[Gambiarra Labs](https://youtube.com/@gambiarralabs)** YouTube channel — with zero Node.js, zero Vite, and zero frontend frameworks: just **Go**, **vanilla HTML/JS**, **`v86` (WebAssembly)**, and a local **Discord Embedded App SDK** bundle.

---

## Notice About ISOs & Copyright (DMCA)

The OS ISO and virtual disk images (`alpine-virt-3.25.1-x86.iso`, `win98.img`, and `doom.img`) are not tracked in the repository and must be supplied locally. Consider the following before redistributing them:

1. **Copyright:** redistribution of proprietary operating systems and game assets requires appropriate rights.
2. **GitHub file size limit:** GitHub blocks regular Git files larger than **100 MiB** (the Windows 98 disk image is **512 MiB**).

To run the project, you need to download or build the images yourself using the instructions below.

---

## Built With

| Component | Role |
| --- | --- |
| **Go (`main.go`)** | Minimalist HTTP server (`net/http`) on port `:8080`, providing native **HTTP Range Requests (`206 Partial Content`)** for on-demand streaming of `win98.img`. |
| **`v86` (`public/v86/`)** | 32-bit x86 emulator running in WebAssembly (`libv86.js`, `v86.wasm`, `seabios.bin`, `vgabios.bin`). |
| **Discord Embedded App SDK (`public/discord-sdk.js`)** | Local ESM bundle imported by the page; the current code does not initialize or connect the SDK. |
| **Vanilla HTML/CSS/JS (`public/index.html`)** | Bootloader-style menu (`[1] Alpine Linux`, `[2] Windows 98 SE`, `[3] DOOM`), view switching, and an attempted `serial0`-based auto-login for Alpine. |
| **QEMU** | Used locally only to create and prepare the raw virtual hard disk images (`.img`) before loading them into `v86`. |

---

## Repository Structure

```text
discordos/
├── go.mod             # Go module (github.com/Xelckis/discordos)
├── LICENSE
├── main.go            # Go HTTP server (:8080)
└── public/            # Files served by main.go
    ├── discord-sdk.js
    ├── index.html     # Bootloader menu + v86 setup for all 3 systems
    └── v86/
        ├── libv86.js
        ├── seabios.bin
        ├── v86.wasm
        └── vgabios.bin
```

`main.go` serves `./public` relative to the current working directory, so run it from the repository root.

---

## Preparing the Images (Alpine Linux, Windows 98 SE & DOOM)

Place the following three files in **`public/`**, next to `index.html`:
- `alpine-virt-3.25.1-x86.iso`
- `win98.img`
- `doom.img`

---

### 1. Alpine Linux (32-bit x86)

1. Go to [alpinelinux.org/downloads](https://alpinelinux.org/downloads/) and download the **Virtual (`alpine-virt`)** ISO for the **`x86` (32-bit)** architecture — `v86` does not run 64-bit kernels.
2. Place it next to `index.html` as `alpine-virt-3.25.1-x86.iso` (or update `cdrom.url` inside `startLinux()` in `index.html` to match your downloaded version).

In `index.html`, Alpine is configured with `512 MB` of virtual RAM and `8 MB` of VRAM. It attempts auto-login by listening for `localhost login:` on `serial0` and sending `root\n` via `keyboard_send_text`; this depends on the guest emitting that prompt over the serial port.

---

### 2. Windows 98 SE (`win98.img` — 512 MB)

Do not install Windows 98 directly inside the browser — use **QEMU** to install it onto a **512 MB raw disk image** (larger disks can cause boot hangs in `v86`).

1. Create an empty 512 MB raw disk image:
   ```bash
   qemu-img create -f raw win98.img 512M
   ```

2. Obtain your own **Windows 98 Second Edition (OEM Full)** installation ISO (for example, from [WinWorld](https://winworldpc.com/product/windows-98/98-second-edition)) and start the installer in QEMU:
   ```bash
   qemu-system-i386 \
     -machine acpi=off \
     -cpu pentium \
     -m 128 \
     -vga std \
     -hda win98.img \
     -cdrom "Windows 98 Second Edition.iso" \
     -boot d
   ```
   *(If your ISO isn't bootable from CD, add `-fda win98boot.img` and replace `-boot d` with `-boot a`.)*

3. Finish installing Windows 98 normally. If you chose a minimal install and later want **Paint** or **Minesweeper**, boot the disk with `-boot c` and the installer CD still attached, then go to **Control Panel → Add/Remove Programs → Windows Setup**.

4. Always shut down cleanly via **Start → Shut Down** to avoid corrupting FAT32.

5. Check the exact logical file size in bytes:
   ```bash
   stat -c%s win98.img
   ```
   For a 512 MB disk this is `536870912` (already set as `hda.size` in `index.html`). **Always use the logical size, never "size on disk".**

6. Move `win98.img` next to `index.html`.

### 3. DOOM via FreeDOS + FastDoom (`doom.img` — 64 MB)

1. Create an empty 64 MB raw disk image:
   ```bash
   qemu-img create -f raw doom.img 64M
   ```

2. Download the **FreeDOS 1.4 LiveCD** and its boot floppy image from [freedos.org](https://www.freedos.org/download/), then install it using QEMU (adjust the paths to the downloaded files):
   ```bash
   qemu-system-i386 \
     -hda doom.img \
     -fda FD14BOOT.img \
     -cdrom FD14LIVE.iso \
     -boot a \
     -m 32
   ```
   *(Select the **Plain DOS system** installation to keep the disk small.)*

3. Download **[FastDoom 1.3.0](https://github.com/viti95/FastDoom/releases)** and obtain **`DOOM1.WAD`** (official Shareware v1.9, exactly `4,196,020` bytes).
   > **Important:** keep the exact filename `DOOM1.WAD` (DOS 8.3 format). Do not use `freedm1.wad` with FastDoom 1.3.0, as its experimental Freedoom support hangs at `Init DOOM refresh daemon`.

4. Mount `doom.img` on Linux, keep only **`FDOOM13H.EXE`** (plus helper/config files) so the 64 MB image doesn't fill up, and copy **`DOOM1.WAD`**:
   ```bash
   LOOP=$(sudo losetup --find --show -P doom.img)
   sudo mkdir -p /mnt/freedos
   sudo mount "${LOOP}p1" /mnt/freedos

   sudo mkdir -p /mnt/freedos/DOOM
   sudo cp -r FastDoom/* /mnt/freedos/DOOM/
   sudo find /mnt/freedos/DOOM -maxdepth 1 -iname 'FDOOM*.EXE' ! -iname 'FDOOM13H.EXE' -delete
   sudo find /mnt/freedos/DOOM -maxdepth 1 -iname 'FDM*.EXE' -delete
   sudo cp DOOM1.WAD /mnt/freedos/DOOM/DOOM1.WAD
   ```

5. Append autostart lines to `/mnt/freedos/FDAUTO.BAT`:
   ```bash
   sudo tee -a /mnt/freedos/FDAUTO.BAT << 'EOF'

   cd \DOOM
   FDOOM13H.EXE -fps
   EOF
   ```

6. Safely unmount and move `doom.img` next to `index.html`:
   ```bash
   sudo umount /mnt/freedos
   sudo losetup -d "$LOOP"
   ```

---

## Running Locally

Install the Go version specified in `go.mod` (or a compatible newer version), prepare the images as described above, and run from the repository root:

```bash
go run main.go
```

Open `http://localhost:8080` in your browser and test all three options:
- **`[1] Alpine Linux (x86)`**
- **`[2] Windows 98 SE`** *(click the screen to lock the mouse; press `Esc` to release)*
- **`[3] DOOM (FreeDOS)`** *(`Arrow keys` = move | `Ctrl` = fire | `Space` = open doors)*

---

## Running Inside a Discord Voice Call (Discord Activity)

**The current page only imports the SDK; it does not initialize it or establish a Discord connection.** The following configuration exposes the page to Discord, but completing and testing Activity integration requires additional implementation.

1. Create an application in the [Discord Developer Portal](https://discord.com/developers/applications).
2. Under **Installation**, enable **User Install** and **Guild Install**.
3. Under **Activities → Settings**, toggle **Enable Activities**.
4. With the Go server running on port `8080`, expose it over HTTPS using Cloudflare Tunnel:
   ```bash
   cloudflared tunnel --url http://localhost:8080
   ```
5. Under **Activities → URL Mappings**, map the `/` prefix to your tunnel domain (`your-tunnel.trycloudflare.com`).
6. After implementing the required SDK integration and completing Discord's application configuration, test launching the app from a voice channel.

---

## License

See [LICENSE](./LICENSE) for details regarding the code in this repository. `v86`, `@discord/embedded-app-sdk`, Alpine Linux, FreeDOS, FastDoom, and the respective operating systems/games are governed by their own licenses.
