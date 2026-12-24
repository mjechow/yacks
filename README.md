# YACKS

**Yet Another Compile Kernel Script** — a custom Linux kernel build system for
Ubuntu / Linux Mint desktops.

YACKS downloads the Ubuntu mainline kernel config from
<https://kernel.ubuntu.com/~kernel-ppa/mainline/>, applies hardware-specific
optimizations, disables all debug/tracing overhead, and compiles the kernel into
installable `.deb` packages.

## What It Does

1. Checks whether the kernel source tree is up to date with its upstream remote
   (`git ls-remote` comparison, no fetch required); warns if behind.
   The kernel version is read directly from `linux/Makefile` (no tags required).
2. Fetches the matching Ubuntu mainline `.deb` and extracts its `.config`
   (falls back to the running kernel config if the download fails)
3. Merges hardware-specific config fragments from `fragments/` using
   `scripts/kconfig/merge_config.sh` for proper Kconfig dependency resolution
   (see [Target Hardware](#target-hardware) and [Config Fragments](#config-fragments))
4. Builds the kernel with `make bindeb-pkg`, producing `linux-image`,
   `linux-headers`, and `linux-libc-dev` packages, then prompts to install them

## Who Is It For

Anyone running Linux Mint or Ubuntu on AMD Zen 4 hardware who wants a
stripped-down, performance-tuned kernel without distro debug overhead. The
config is opinionated — it disables WiFi, Intel/NVIDIA GPU drivers, game
controllers, and dozens of unused subsystems to reduce build time and kernel
size.

## Target Hardware

AMD Zen 4 (Ryzen 9 7950X3D), AMD GPU (RX 9070), Linux Mint 22.3.
See `fragments/cpu-amd-zen4.config` and `fragments/hardware-desktop.config` for
the full hardware profile.

## Firmware

No manual firmware installation is needed. The onboard NIC identifies as
`RTL8125B, XID 641` and requests `rtl_nic/rtl8125b-2.fw`, which ships in the
`linux-firmware` package.

`r8169` is a module (`CONFIG_R8169=m`) and loads its firmware from the root file
system. Built in, `initramfs-tools` would add the firmware of every chip the
driver supports to the initrd and warn about each file it does not find.

If a firmware warning does appear, check which chip the driver reports before
treating it as a real gap:

```bash
journalctl -k -g r8169      # look for "RTL8125B, ..., XID 641"
```

## Requirements

- GCC 13+ (required for `-march=znver4`)
- git
- ccache
- dpkg-deb (included in dpkg on Debian/Ubuntu)
- Kernel sources cloned into a `linux/` subdirectory (see Quick Start)

## Quick Start

Currently tested against the `linux-rolling-stable` branch, which always tracks
the newest stable series. Use `linux-rolling-lts` instead if you prefer longer
support over newer features — the build itself works with either.

```bash
# Clone the kernel sources next to the scripts
git clone --branch linux-rolling-stable \
  https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git

cd ..

# Build (prompts to install at the end)
./buildKernel.sh
```

## Configuration

Edit variables at the top of `buildKernel.sh` before running:

| Variable    | Default        | Description                                              |
| ----------- | -------------- | -------------------------------------------------------- |
| `DEBUG`     | `0`            | Set to `1` for debug output (also enables VERBOSITY)     |
| `VERBOSITY` | `0`            | Set to `1` for verbose `make` output                     |
| `REV`       | _(empty)_      | Optional revision suffix (e.g. `REV=2` → `user-host-2`)  |
| `N_PROC`    | `$(nproc) + 2` | Parallel make jobs (max 1.5x cores for I/O-bound builds) |

The build uses a **separate ccache directory** (`ccache_kernel/`, 10 GB max) to
avoid interfering with your regular ccache.

Additional commands:

```bash
./buildKernel.sh -h            # show help (--help)
./buildKernel.sh -l            # list all installed kernels, marks the running one (--list)
./buildKernel.sh -c            # clean build artifacts, archive debs to old/, keeps newest 3 (--clean)
./buildKernel.sh -p            # remove old installed kernels, keeps newest 2 + distro (--purge-old)
```

## Key Optimizations

- **CPU tuning:** `-march=znver4 -mtune=znver4` via KCFLAGS. The Kconfig x86-64
  processor family choice was removed in 6.15, so KCFLAGS is the only remaining
  route; `X86_NATIVE_CPU` is deliberately off because it hardcodes
  `-march=native` on the build host.
- **CPU frequency:** `amd_pstate` in active mode — the driver registers as
  `amd-pstate-epp` and the firmware picks frequencies via the
  `energy_performance_preference`, so the compiled-in schedutil default only
  applies if the mode is switched to passive/guided.
- **Preemption:** Full preempt with `PREEMPT_DYNAMIC` + 1000 Hz timer
- **Scheduler:** `SCHED_AUTOGROUP` (prevents `make -j32` from starving the
  desktop); `SCHED_CACHE` off, see decisions
- **Memory:** THP with ALWAYS, Multi-Gen LRU, PER_VMA_LOCK
- **Wine/Proton:** `NTSYNC` built in, so `/dev/ntsync` always exists — as a
  module nothing autoloads it and Wine silently falls back to esync/fsync
- **Swap:** zswap with zstd compressor (default on)
- **Network:** BBR congestion control, FQ/FQ_CODEL/CAKE qdisc
- **I/O:** kernel default (`none`) for NVMe — no scheduler tuning needed
- **Modules:** zstd compression
- **Security:** AppArmor (Mint default); SELinux, Smack, TOMOYO and IPE off
- **Stack unwinder:** ORC instead of the frame pointers in the Ubuntu base, see
  decisions
- **Debug:** All tracing, kprobes, BTF, DWARF, KASAN, etc. disabled

## Disabled Subsystems

To reduce build time and kernel footprint, the following are disabled:

<!-- pyml disable line-length -->
| Category | Disabled |
| --- | --- |
| GPU drivers | Intel (i915, Xe), Nouveau, legacy AMD radeon |
| Wireless | WiFi stack, NFC, WiMAX, hamradio, CAN, ISDN |
| Legacy buses | PCMCIA, FireWire, InfiniBand, parallel port, floppy |
| Legacy storage | All PATA/IDE drivers; unused SATA add-in controllers (Promise, SIL, NV, VIA, ULI, MV…) |
| NICs | ~60 unused vendors; other Realtek PCI chips (8139, RTASE); VMware VMXNET3; enterprise cards (Chelsio, Broadcom bnx2x); ~30 legacy USB network adapters; DSA switch chips, WAN cards, cellular modems (WWAN), PoE controllers |
| Storage HBAs | All SCSI HBA drivers (Fibre Channel, SAS, iSCSI), including LSI Fusion MPT; FCoE stack; Arcmsr, SYM53C8XX; SCSI target |
| Filesystems | XFS, ReiserFS, JFS, NILFS2, EROFS, OCFS2, GFS2, Ceph, OrangeFS, AFS, 9P, Coda, HFS/HFS+, Minix, ROMFS, CRAMFS, UFS, NFS (client and server), ksmbd |
| Network storage | NVMe/TCP, NVMe target, Ceph RBD, ATA over Ethernet |
| Protocols | IPX, X.25, DECnet, ATM, TIPC, DCCP, RDS, SCTP, L2TP, WireGuard, OpenVPN offload, PPTP and IPsec (VPN handled by Fritz!Box router), RxRPC, kernel TLS, KCM, vsock, MCTP, Phonet, LAPB, LLC2, IEEE 802.15.4, B.A.T.M.A.N., Open vSwitch, IPVS, ipset, legacy ebtables, 6LoWPAN; GSM mux, HDLC and SLIP line disciplines |
| Virtualisation | All guest support (`HYPERVISOR_GUEST`: KVM, Xen, Hyper-V, ACRN, Bhyve, Jailhouse), vDPA, staging drivers — KVM as a host stays on |
| Media | TV tuners, DVB, radio, SDR, IR remote controls, raw camera sensors — UVC webcam kept |
| Input | Touchscreen, tablet/pen, the whole joystick/gamepad subsystem (`INPUT_JOYSTICK`, joydev, XInput) and the HID gamepad drivers (PlayStation, Steam, Sony, Nintendo, Microsoft, Thrustmaster, Saitek, …) plus Logitech force-feedback; laptop touchpad drivers (ALPS, Elan, Synaptics, Cypress, TrackPoint, FocalTech). `HID_LOGITECH` itself stays enabled for Unifying and Lightspeed receivers (`HID_LOGITECH_DJ`); the Logi Bolt receiver runs on `hid-generic` and `hid-multitouch`. Laptop sensor hubs and touch controllers (Intel ISH and THC, AMD SFH) |
| Crypto HW | Non-AMD accelerators: Intel QAT, Marvell/Cavium NITROX+ZIP, VIA Padlock, Atmel secure elements |
| Platform | Intel IOMMU, NumaChip, NUMA balancing; ChromeOS, Surface, Mellanox, Dell and ThinkPad platform drivers; laptop PCIe card readers (Realtek, Alcor) |
| Industrial / embedded | IIO (sensors), MTD (flash), I3C, GNSS/GPS, CXL, DCA, Greybus, COMEDI, HSI, SPI, PWM, serial device bus, small LCD panels, UIO, GPIB, IPMI |
| Accessibility | Braille console, Speakup screen reader |
| Sound | The whole HDA stack and all of ASoC (`SND_SOC`) — every audio device here is USB, so HDMI/DP display audio, Intel SOF/AVS and AMD ACP all go with one symbol. Drops sound modules from 629 to 105. PCI sound cards are off as well |
| Storage | MMC/SD and Memory Stick — the card readers are USB mass storage; UFS; Micron PCIe SSDs (mtip32xx) |
| USB | Gadget mode (this PC acting as a USB device) |
| Misc | Hardware watchdog, NTB, FPGA, PMBus sensors, gameport, in-kernel headers (`IKHEADERS`) |
<!-- pyml enable line-length -->

Drivers for devices that are only plugged in now and then stay on, even when no
module is loaded: printer, USB serial (Arduino, CH341, CP210x, FTDI), USB storage
and phone tethering. Check these before removing a driver because `lsmod` does not
list it.

`DM_CRYPT` stays on although no volume is encrypted yet: the planned reinstall puts
btrfs on LUKS2 and encrypts swap. LVM is not planned.

## Config Fragments

Kernel config customizations are split into composable fragments under
`fragments/`, merged by `scripts/kconfig/merge_config.sh`. Each fragment groups
related options so only the relevant files need to change when hardware changes.

<!-- pyml disable line-length -->
| Fragment | Contents |
| --- | --- |
| `base.config` | Compiler/LTO, zstd, zswap, scheduling, preemption, timer, security, debug, module signing; disables kexec and kdump |
| `cpu-amd-zen4.config` | Ryzen 9 7950X3D: P-state, EDAC, SMBus, AES-NI, ACPI, PCIe, hardware monitoring |
| `gpu-amd.config` | RX 9070 (RDNA 4): enables amdgpu with ROCm/KFD (`HSA_AMD`) and Vulkan compute |
| `sound-usb.config` | The audio actually in use: USB only — the ALC4080 is wired to an internal USB port on X670E, not to the HDA bus |
| `sound-hdmi.config` | Display and APU audio switched off, for both GPUs; also the iGPU's entire kernel-config surface. Swap the negatives to re-enable HDMI/DP sound |
| `network-realtek.config` | RTL8125 2.5GbE, Bluetooth; disables WiFi, all other NIC vendors, Fujitsu Extended Socket, legacy USB network adapters; BBR/FQ/Cake |
| `storage.config` | NVMe, SATA, SCSI, filesystems; device mapper with dm-crypt for LUKS; disables PATA, unused SATA controllers, exotic FS, NFS, ksmbd, NVMe/TCP, NVMe target, Ceph RBD, AoE, UFS, enterprise HBA/FCoE |
| `hardware-desktop.config` | USB, HID, SD card readers, UVC webcam, watchdog off, no-AMD crypto accelerators; disables laptop touchpad drivers, sensor hubs, PCIe card readers, Fujitsu and ThinkPad platform drivers |
| `hardening.config` | Hardening beyond the Ubuntu baseline: `BUG_ON_DATA_CORRUPTION`, `IO_STRICT_DEVMEM`, no slab merging, no vsyscall page; disables unused interfaces exposed to local users (kernel TLS, IPsec, RxRPC, AF_ALG AEAD/RNG, KCM, vsock) |
<!-- pyml enable line-length -->

## Patches

Anything in `patches/*.patch` is applied to the kernel tree with `git apply`
after `buildKernel.sh` resets it, in filename order. The directory sits outside
`linux/`, so the `git reset --hard` and `git clean -dfx` that start every build
cannot remove it, and because `git apply` creates no commits the upstream
freshness check keeps comparing like with like.

The build stops if a patch does not apply. It also stops, with a different
message, when a patch is already present in the tree — that is what a patch
landing upstream looks like, and the fix is to delete the file. If `linux/`
carries commits its upstream branch lacks, the patch may sit in one of those
instead, and the build stops telling you to keep the file. A patch that landed
in edited form no longer applies in either direction; when a commit newer than
the patch's `Date:` carries its `Subject:`, the build names that commit. Patches
are meant to be temporary; each one is kept in mail format (`Subject:`, `Date:`)
and carries its `Link:` to the posting it came from.

Nothing may reformat these files: `patches/` is excluded from the
`trailing-whitespace` and `end-of-file-fixer` hooks, and an editor that trims on
save needs the same exemption. In a unified diff the whitespace is data — a blank
context line is a lone space, and the two hooks together turn the final one into
nothing and then delete it, after which `git apply` reports a corrupt patch. The
bytes are the artifact.

No patch is carried at present; `patches/` exists only while one is.

## Config Fragment Order

Fragments are applied in the order listed; later fragments take precedence on
conflicts. `merge_config.sh` runs `make olddefconfig` after the merge, so
Kconfig `select` and `depends` chains are always resolved correctly.

## Project Structure

```text
buildKernel.sh       Main build orchestrator
fragments/           Composable Kconfig fragments (merged by merge_config.sh)
patches/             Kernel patches, re-applied after every tree reset (absent when empty)
tools/               knobbench + measure.sh (runtime knob comparison)
linux/               Kernel source tree (cloned separately, not tracked)
ccache_kernel/       Dedicated ccache directory (generated)
```

## Measuring Runtime Knobs

`tools/` holds a small benchmark for the knobs that are switchable without a
rebuild — preemption model, cpuidle governor, THP mode and `SCHED_CACHE` LLC
aggregation — so a config change can be decided on numbers instead of
reputation. It needs no external dependencies.

```bash
make -C tools                  # build as your normal user
sudo ./tools/measure.sh        # sysfs writes need root; state is restored on exit
```

`knobbench` can also be run alone for a single sub-benchmark: `pingpong`
(wakeup latency under load), `idlewake` (timer wakeup from a deep C-state),
`tlb` (random access over a 1 GiB working set) or `spread` (threads hammering one
shared buffer, `spread [MiB] [threads]`, default 24 and 8). See the decisions section for what the
current settings were chosen on.

`pingpong`, `idlewake` and `tlb` pin to CCD0 (the 96 MB L3 chiplet) for
reproducibility. `spread` deliberately does not: `SCHED_CACHE` aggregates the
threads of one process onto a single LLC, so it only shows up when the balancer
is free to place them. The buffer fits in either CCD's L3, which makes
co-location worth something, and the run reports the share of CPU samples that
landed on the busiest LLC — so a throughput number always comes with the
placement that produced it.

Both arguments matter for what the run can show. A 64 MiB set no longer fits the
32 MB CCD, which is where the V-Cache one wins by 2.2x; and above 6.4 runnable
threads per 16-CPU LLC the kernel stops aggregating at all, so the default 8 sees
the mechanism engage and then let go, while 4 to 6 keep it valid throughout.

### Reference run

Plain `tools/knobbench`, no arguments, on the running defaults — `preempt=full`,
cpuidle governor `menu`, THP `always`. Kept as the comparison point for the next
version bump.

| sub-benchmark | unit | p50 | p90 | p99 | p999 | max |
| --- | --- | --- | --- | --- | --- | --- |
| `pingpong` | µs | 4.45 | 4.51 | 5.77 | 2550 | 2808 |
| `idlewake` | µs | 84.9 | 355.6 | 512.5 | 519.3 | 673.9 |
| `tlb` | ns/access | 78.07 | — | — | — | — |
| `spread` | M ops/s | 1592 | — | — | — | — |

Kernel `7.3.11-mirko-mars-4`, GCC 15.2. Every column is the median of five runs,
except `tlb` with one run. `pingpong` p50 spread 4.43–4.46 µs, `spread`
1536–1621 M ops/s with 99-100% of CPU samples on one LLC every time. The
`idlewake` p50 is bimodal: the five runs gave 82.9–85.3 µs, a sixth 341 µs. `tlb`
ran 50.0 M chase steps with `AnonHugePages` at 1 GiB — the whole working set went
huge.

`spread` only belongs in a baseline table because `SCHED_CACHE` is off. With it
compiled in, throughput tracks whichever LLC the aggregation picked that run, and
a single number means nothing without the placement share beside it.

## Linting

CI runs [pre-commit](https://pre-commit.com) on every pull request against
`main`. The same hooks run locally before each commit:

```bash
# Install pre-commit hooks (one-time setup)
pip install pre-commit
pre-commit install

# Run all hooks manually
pre-commit run --all-files
```

**shfmt style:** 2-space indent (`-i 2`), case indent (`-ci`), space after
redirect (`-sr`), keep column alignment (`-kp`).

**C code:** no linter, but the `build-knobbench` hook compiles `tools/` with
`-Wall -Wextra` whenever `knobbench.c` or its `Makefile` changes, locally and in
CI. A compile catches more in a file this size than `clang-tidy` would.

## Kernel Config Gotchas

- Before merging, `buildKernel.sh` checks every fragment symbol against the
  `Kconfig` tree and warns about names that do not exist in this kernel version.
  Such entries are silent no-ops: `merge_config.sh -m -Q` does not report them,
  and the diff check below cannot see them either because no transition ever
  happens. Symbols get renamed (`USB_ASIX` → `USB_NET_AX8817X`) or removed
  (`GENERIC_CPU`, `X86_64_V3` dropped in 6.15) on version bumps, so treat every
  entry in this warning as a broken intent, not as harmless legacy.
- `merge_config.sh` warns on conflicts (later fragment wins) and on fragment
  values that did not make it into the final `.config` (missing dependencies or
  removed symbols). After a kernel version bump, watch for these warnings and
  also check the generated `.diff` file to catch renamed or removed options.
- Options set in a fragment that are overridden by a Kconfig `select` in a
  later `olddefconfig` pass will appear in the diff as reverted — this is
  expected; move conflicting options to the fragment that enables their parent.
- The generated `.diff` compares `config-<ver>-<localversion>.pre` (Ubuntu base
  plus fragments, before `olddefconfig`) with the final
  `config-<ver>-<localversion>`; both stay next to the script. Before each
  build, `buildKernel.sh` scans the `.diff` for any transition involving `n`
  (`n -> y`, `n -> m`, `y -> n`, `m -> n`) and warns if any are found. These
  indicate a fragment value was overridden by
  `olddefconfig`, typically because a `select` dependency pulled something back
  in. To fix: find the selecting parent with
  `grep -rn "select CONFIG_FOO" linux/ --include="Kconfig"`, then disable
  that parent in the appropriate fragment. Note: `scripts/config` silently
  ignores unknown symbol names — always verify the exact symbol in the Kconfig
  tree, not just the driver name.

## Decisions

- **Secure Boot / MOK enrollment:** not used. Stationary desktop, no disk
  encryption, no threat model that Secure Boot addresses.
- **Module signing:** `MODULE_SIG_ALL=y`. With `MODULE_SIG=y` but nothing signed,
  every module load sets `TAINT_UNSIGNED_MODULE`. The key is generated per build
  and its public half lands in the matching vmlinux, so it does not need to
  survive the `git clean -dfx` in `reset_kernel_src`. This also keeps
  `module.sig_enforce=1` available as a cmdline-only hardening step.
- **GCC plugins (`KSTACK_ERASE`, `RANDSTRUCT`, `LATENT_ENTROPY`):** off —
  `base.config` keeps `GCC_PLUGINS` unset. GCC 15 rejects both native
  alternatives (`-frandomize-layout-seed-file`, `-fsanitize-coverage=stack-depth`),
  so plugins via `gcc-15-plugin-dev` would be the only route, and none of them
  pays for itself here:
  - `KSTACK_ERASE` largely duplicates `INIT_STACK_ALL_ZERO=y`, which already
    zeroes uninitialized stack variables. What remains is a shorter lifetime for
    stale stack data, at ~1% on a kernel compile and more on syscall-heavy work.
  - `RANDSTRUCT` relies on a secret seed, but the headers package copies all of
    `scripts/`, so `scripts/basic/randstruct.seed` lands readable by every local
    user under `/usr/src/linux-headers-<ver>/`. On top of that the GCC plugin pads
    every bitfield, forces `MODVERSIONS` and breaks forensics tools such as
    Volatility.
  - `LATENT_ENTROPY` targets entropy-starved embedded systems.
- **Unused kernel interfaces:** off when nothing on this machine uses them and a
  local user can reach them — each one is attack surface without a benefit.
  - Kernel TLS: TLS libraries encrypt in userspace, and the RTL8125 has no TLS
    offload. Needed for `xprtsec=tls` NFS mounts, NVMe/TCP with TLS or a web
    server that uses `sendfile` over TLS.
  - IPsec and RxRPC: the Fritz!Box router handles the VPN, and AFS is off.
  - `AF_ALG` AEAD and RNG: `CRYPTO_USER_API_HASH` and `CRYPTO_USER_API_SKCIPHER`
    stay on because Bluetooth uses them.
  - `VSOCKETS`: needed only for host-guest sockets of virtual machines.
  - Kept on: `IO_URING` (VS Code, Discord), `USER_NS` (Flatpak, Steam) and `QRTR`
    (ModemManager).
- **3D V-Cache mode:** left at the `frequency` default. `cache` mode parks the
  non-V-Cache CCD and suits games better, but this machine games less than 10 %
  of the time. Switching is a runtime concern
  (`/sys/bus/platform/drivers/amd_x3d_vcache/*/amd_x3d_mode`), not a kernel
  config one.
- **Debug and tracing options:** off, but for build time and image size, not as a
  matter of principle — anything without a runtime cost is fair game when there
  is a use for it. Two findings worth keeping: `FUNCTION_TRACER` is the option
  that costs (an `__fentry__` call per function); `FTRACE=y` with
  `FUNCTION_TRACER=n` still yields `TRACING`, `TRACEPOINTS`, `EVENT_TRACING`,
  `BPF_EVENTS` and the `osnoise`/`timerlat` latency tracers at NOP-patched cost.
  DWARF carries no runtime cost at all — its debug sections are never loaded.
- **Stack unwinder: ORC.** Frame pointers cost a prologue and epilogue in every
  function call and take `RBP` away from the compiler; the Kconfig help puts that
  at 5-10% of kernel performance. ORC moves the work into tables that are read
  only when a trace is taken, 5.3 MB in vmlinux on 7.3.11. Stack traces and
  `perf` kernel call graphs keep working. Measured on 7.3.11 together with the
  removal of `LATENCYTOP`, `DEBUG_VFS`, `HYPERVISOR_GUEST`, `NUMA_BALANCING`, the
  unused LSMs, `INTEL_IOMMU` and `X86_NUMACHIP`: `pingpong` p50 4.65 -> 4.45 us
  (-4.3%), p99 6.11 -> 5.77 us, medians of five runs with no overlap in p50. The
  share of each option is not separated.
- **`SCHED_CLASS_EXT` (sched\_ext):** off, because the userspace half is missing.
  Mint 22.3 packages no `scx` schedulers, and without one the kernel keeps using
  EEVDF, so enabling it changes nothing on its own. It also pulls in a hard
  dependency chain — `SCHED_CLASS_EXT` needs `DEBUG_INFO_BTF`, which needs DWARF;
  `olddefconfig` silently drops both if `DEBUG_INFO_NONE` stays set. Revisit if
  `scx_lavd` is ever built from source.
- **Display audio (HDMI/DP): off, and with it the entire HDA stack.** Sound over
  the monitor is not wanted here; every audio device on this machine is USB. The
  discrete GPU's HDMI/DP codec was the only HDA codec present, so once display
  audio goes there is nothing left for HDA to drive. Removing it needs more than
  `SND_HDA_INTEL=n` — `SND_HDA_ACPI` and, on an AMD box of all things,
  `SND_SOC_INTEL_AVS` (via `SND_SOC_HDA`) both select the hidden `SND_HDA` core
  back in. Disabling `SND_SOC` at the root settles it and takes Intel SOF/AVS and
  AMD ACP with it: sound modules drop from 629 to 105.
  Consequences, in case sound ever goes missing: nothing can play over
  DisplayPort or HDMI, and enabling the Raphael iGPU for display output would
  need `SND_HDA_INTEL` back. All of it sits in `fragments/sound-hdmi.config`,
  which stays registered in `FRAGMENT_FILES` so the symbols keep being validated
  on every build — a fragment left out of that array is checked by nothing and
  rots unnoticed until the day it is needed.
- **GPU compute: ROCm and Vulkan.** KFD (`HSA_AMD`) is on for ROCm/HIP: in
  llama.cpp, ROCm's prefill is faster than RADV's, and it handles MoE models
  better. RADV needs only the DRM render node. `HSA_AMD` selects `DRM_AMDGPU_USERPTR`, which
  RADV's `VK_EXT_external_memory_host` depends on — turning `HSA_AMD` off again
  requires setting `DRM_AMDGPU_USERPTR=y` explicitly.
- **Game controllers:** disabled consistently rather than half-enabled. A
  controller attached later needs a kernel rebuild.
- **Promontory 21 chipset temperature (`SENSORS_PROM21_XHCI`, new in 7.2):** on,
  and it works from 7.3.4. PROM21 is the IP behind both the 6xx and 8xx
  chipsets; both chipset xHCI functions on this X670E are the 600-series
  `[1022:43f7]`, which the `xhci-pci-prom21` glue claims since upstream commit
  `29381088ac50`, backported to 7.3.4. Both functions bind and `sensors` gains
  `prom21_xhci-pci-1300` and `prom21_xhci-pci-1500` — one per die, 57.4 °C and
  62.8 °C at idle against 58 °C Tctl, so the conversion derived on 800-series
  silicon holds here. USB is unaffected: the devices behind both controllers
  enumerate normally and the boot log carries no new xHCI complaints.
- **`PREEMPT_LAZY`:** rejected on measurement. `preempt=lazy` is switchable at
  runtime regardless of this symbol — `sched_dynamic_mode()` gates it on
  `ARCH_HAS_PREEMPT_LAZY`, which x86 selects — so it was compared directly
  against `full`. Wakeup round-trip for a latency-sensitive thread sharing a
  core with a CPU-bound one: p50 5.15 us on `full` versus 1.00 ms on `lazy`,
  exactly one tick at `HZ=1000`, which is the designed behaviour — the wakeup
  waits for the next tick instead of preempting. The test is adversarial by
  construction, but `lazy` showed no upside anywhere, so `full` stays.
  Note that on x86 `sched_dynamic_mode()` accepts only `full` and `lazy`;
  `none` and `voluntary` are compiled out when the arch supports lazy.
- **`SCHED_CACHE` (new in 7.2):** off. It aggregates the threads of one process
  onto a single LLC, which on paper suits the asymmetric L3 here (96 MB on CPUs
  0-7,16-23, 32 MB on 8-15,24-31). On this machine there is nothing for it to do:
  the ordinary balancer already put all threads on one CCD in every single run at
  4, 6 and 8 threads, and where placement matches, throughput matches to within
  0.2% — medians 829.1 against 829.0 M ops/s at 4 threads, 1228.7 against 1227.6
  at 6, 1621.9 against 1624.2 at 8, ten interleaved pairs each on a shared 24 MiB
  buffer.
  What it does add is ~220 ns per context switch in `account_mm_sched()`, called
  from `update_curr()` whatever the affinity — `pingpong` p50 5.15 us against
  4.92 us with the symbol compiled out — and placements the balancer would not
  have made: threads straddling both CCDs, at 33% to 42% below a co-located run.
  Back-to-back aggregating processes are where it goes wrong, and that
  reproduces. Ten consecutive runs with it enabled fragmented 5 of 10, then 5 of
  10 again in a later session, then 7 of 10 in a second block started
  immediately after the first with no toggle in between. With it disabled: 0 of
  20. The same ten enabled runs alternated one-for-one with disabled runs: 0 of
  10. So the trigger is not the toggle but the absence of a gap — a disabled run
  buys three seconds in which no aggregation decision is taken, and that is
  enough to clear it. Why a preceding aggregating process biases the next one is
  unexplained; the per-LLC counters are decremented on dequeue with an underflow
  guard, so there is no obvious leak to point at. It matters because starting
  multithreaded processes back to back is ordinary desktop behaviour, not a
  contrived case.
  Cache size never enters the decision anyway: `task_cache_work()` picks the LLC
  with the highest accumulated occupancy, and the one capacity test,
  `exceed_llc_capacity()`, reads `mm->sc_stat.footprint`, which is only raised
  from `task_numa_fault()` and stays zero on this single-node box, where
  `NUMA_BALANCING` is off.
  Switchable at runtime via `/sys/kernel/debug/sched/llc_balancing/enabled` when
  compiled in, but there is no Kconfig or cmdline for the default, so off in the
  config is the only way to get it without a boot-time write.
- **`TRANSPARENT_HUGEPAGE_ALWAYS`:** chosen on measurement, 91.2 -> 77.6 ns per
  random access over a 1 GiB working set (-15%), reproducible across runs, with
  `AnonHugePages` confirming the mapping went huge only under `always`.
- **cpuidle governor:** `menu` and `teo` are both compiled in and there is no
  Kconfig for the default — selection is by `.rating` (menu 20 beats teo 19), so
  `menu` wins unless `cpuidle.governor=` says otherwise. Measured timer wakeup
  from a deep C-state: `teo` held a p50 of 86-96 us across runs while `menu`
  scattered between 86 and 341 us; p90/p99 were comparable. The kernel config is
  deliberately left alone so the governor stays switchable at runtime.

## Roadmap

Open items live in [todo.md](todo.md): the `SCHED_CACHE` misplacement
investigation. It also lists the hardening options decided against.
