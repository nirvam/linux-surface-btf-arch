# linux-surface-btf (Arch Linux)

Automated GitHub Actions build of the [`linux-surface`](https://github.com/linux-surface/linux-surface) Arch Linux kernel with **BTF (`CONFIG_DEBUG_INFO_BTF=y`)** enabled for eBPF CO-RE tools (such as `dae` and `honk-core`).

## Differences from Upstream

1. **BTF enabled**: Removes the debug-info disabling block in `pkg/arch/kernel/arch.config`, preserving Arch's default `CONFIG_DEBUG_INFO_DWARF5=y`, `CONFIG_DEBUG_INFO_BTF=y`, and `CONFIG_DEBUG_INFO_BTF_MODULES=y` from `config.x86_64`.
2. **Isolated package name**: Sets `pkgbase=linux-surface-btf` (producing `linux-surface-btf` and `linux-surface-btf-headers`) so it coexists cleanly with the official `[linux-surface]` pacman repository without requiring `IgnorePkg`.
3. **Tracks upstream `arch-*` releases**: Checks daily for new `arch-*` release tags from `linux-surface/linux-surface` and publishes builds idempotently to GitHub Releases.

## Install

```bash
mkdir -p ~/Downloads/linux-surface-btf && cd ~/Downloads/linux-surface-btf
gh release download --repo nirvam/linux-surface-btf-arch -p '*.pkg.tar.zst' -p 'SHA256SUMS'
sha256sum -c SHA256SUMS
sudo pacman -U ./linux-surface-btf-*.pkg.tar.zst
```

If Secure Boot is enabled, sign the kernel image after installation (e.g., with `sbctl`):

```bash
sudo sbctl sign -s /boot/vmlinuz-linux-surface-btf
```

After updating your bootloader and rebooting, verify BTF support:

```bash
ls -lh /sys/kernel/btf/vmlinux
zgrep -E 'CONFIG_DEBUG_INFO_BTF|CONFIG_BPF_SYSCALL' /proc/config.gz
```
