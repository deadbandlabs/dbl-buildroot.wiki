# Build Variants

This repository provides two build variants: `release` (the default) and `debug`.

## Quick start

```bash
make
make debug
```

The first command builds the release image. The second builds the debug image with debug symbols and verbose firmware. The `make release` and `make debug` commands are aliases for the release and debug targets. To run a specific Buildroot target in debug mode, pass the mode explicitly as `make MODE=debug <target>`.

## Host toolchain

To prevent rebuilding the toolchain, ccache and the host build path are shared between release and debug:

```bash
CCACHE_DIR=$PWD/output/ccache make debug
```

Host sharing is enabled by default. If release host tools are missing, the debug build automatically runs `make MODE=release host-toolchain` first. It then symlinks `output/debug/host` and `output/debug/build/host-*` to the release equivalents so that host package stamps are reused. See `support/build/share-host-artifacts.sh` for details.

To opt out of host sharing, set `SHARE_HOST_FOR_DEBUG=0`.

To manually prebuild the host toolchain:

```bash
make MODE=release host-toolchain
```

## Configuration fragments

| File | Role |
|------|------|
| `configs/myd_yf135_debug.fragment` | Defconfig debug override fragment |
| `board/myd-yf135/linux-debug.fragment` | Kernel debug Kconfig fragment |
| `board/myd-yf135/uboot-debug.fragment` | U-Boot debug Kconfig fragment |
| `output/<mode>/myd_yf135_debug_defconfig` | Generated debug defconfig (do not edit) |

### Kernel config

The kernel configuration uses a layered model:

- Release: `board/myd-yf135/linux.config`
- Debug: release config plus `board/myd-yf135/linux-debug.fragment`

Super-project externals can inherit this and add project-specific fragments on top.

### Firmware verbosity

| Component | Release | Debug |
|-----------|---------|-------|
| TF-A | `LOG_LEVEL=0`, no `STM32MP_SDMMC` | `LOG_LEVEL=10`, `STM32MP_SDMMC=1` |
| OP-TEE | `CFG_TEE_CORE_LOG_LEVEL=0`, no `CFG_STM32_EARLY_CONSOLE_UART` | `CFG_TEE_CORE_LOG_LEVEL=0`, `CFG_STM32_EARLY_CONSOLE_UART=4` |
| U-Boot | `uboot.config` (`CONFIG_BOOTDELAY=-2`, no stop prompt) | `uboot.config` plus `uboot-debug.fragment` (`CONFIG_BOOTDELAY=3`) |

U-Boot console silence uses the `silent` environment variable. This repository reduces noise in release but does not force a fully silent console by default.

## Regenerating the debug defconfig

The `make debug` command performs the merge inline as part of `_APPLY_DEFCONFIG`; it does not depend on a pre-generated `myd_yf135_debug_defconfig`.

The `make regen-debug-defconfig` target is provided for static inspection: it writes the merged defconfig to `$(O)/myd_yf135_debug_defconfig` to show exactly what the build will apply, including any parent overlays.

```bash
make MODE=debug regen-debug-defconfig
less output/debug/myd_yf135_debug_defconfig
```

## Defconfig merger

All variant merges go through `support/build/merge-defconfig.py`:

```
merge-defconfig.py <output> <base> [delta1 delta2 ...]
```

Each delta overrides keys from prior inputs, except for keys matching `*_FRAGMENT_FILES` (for example `BR2_LINUX_KERNEL_CONFIG_FRAGMENT_FILES` or `BR2_TARGET_UBOOT_CONFIG_FRAGMENT_FILES`), which are appended space-separated.

Both the Makefile and the Nix build (`nix/build.nix`) call this script, so shell-mode and Nix builds produce identical merged defconfigs.

## Super-project integration

For details on passing `BR2_EXTERNAL_EXTRA`, layered defconfig stacking from parent overlays, and the `mkProject` Nix interface, see [Layered defconfig stacking](Parent-Integration#layered-defconfig-stacking).
