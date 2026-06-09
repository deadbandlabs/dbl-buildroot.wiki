# Differences from vendor and community configurations

## Goals

This page records where this repository diverges from the vendor and community
configurations that informed it, and why. The differences follow from two goals
that shaped the project from the start:

- Build every firmware component from its upstream release, with no ST or MYIR
  forks and no out-of-tree patches, so that security fixes and version bumps
  follow upstream directly rather than waiting on a vendor branch.
- Target the MyIR MYD-YF135 specifically, rather than an ST evaluation board, so
  that the device tree and storage configuration match the hardware actually
  shipped on this SOM.

The projects below were valuable starting points. In most cases the differences
arise because those projects made reasonable choices for a different context, a
vendor fork or a different board, whereas this repository follows the upstream
code paths that those choices bypass.

## Reference projects

- [bootlin/buildroot-external-st](https://github.com/bootlin/buildroot-external-st):
  the ST-maintained BR2 external tree. It targets ST evaluation boards and uses
  the ST kernel and OP-TEE forks.
- [BasicCode/STM32MP135_Dev_Board_Buildroot](https://github.com/BasicCode/STM32MP135_Dev_Board_Buildroot):
  a community BR2 configuration for a similar MP135 board. It was a useful
  starting point, though it relies on ST OP-TEE fork DTS constructs that do not
  build against upstream OP-TEE.
- [MYiR-Dev/myir-st-linux](https://github.com/MYiR-Dev/myir-st-linux/tree/develop-yf13x-L6.6.78):
  MYIR's kernel fork, which is v6.6 plus approximately 40 commits. It is used as
  a pinctrl and DTS reference only.
- [MYIR BSP](https://developer.myir.cn/home/user/myProDetail/product_id/35.html):
  the vendor BSP, for which registration is required. It is used to confirm the
  NAND chip identity and the pin wiring.

## NAND chip identity

The published references disagree on the flash part. Some community
documentation and BSP references list a Macronix MX35LF2G24AD, while the part on
this SOM is a Micron MT29F2G01ABAGDWB. Because the OTP geometry and the device
tree both depend on the exact part, this repository confirmed the identity
directly from the MYIR hardware datasheets and from the U-Boot probe output,
which reports `MT29F2G01AB`. The device tree uses `compatible = "spi-nand"` with
`spi-max-frequency = <100000000>` (100 MHz).

## NAND geometry: OTP fuse instead of a hardcoded table

The vendor TF-A fork sets the NAND parameters at the top of
`get_data_from_otp()` and returns before reading the OTP, so it always uses a
fixed geometry (`page_size=2048`, `block_size=128KB`, `nb_planes=2`,
`size=256MB`). That is a reasonable simplification for a BSP that ships a single
known board.

Upstream TF-A instead reads the geometry from the OTP fuse, and this repository
follows that path. The fuse must therefore be burned correctly, with bit 14 set
for two planes. The benefit is that the bootloader stays unpatched; the cost is
that a board fused incorrectly at the factory needs its OTP corrected. Refer to
[NAND parameters and OTP](Boot-Chain#nand-parameters-and-otp) for the bit
breakdown.

## OP-TEE device tree: rebuilt on the upstream reference

The ST OP-TEE fork carries STM32MP1-specific device tree infrastructure that is
not present in upstream OP-TEE 4.3.0. Configurations built on that fork inherit
those nodes. Because this project targets upstream OP-TEE, where the same
configuration is implemented in C rather than driven from the device tree, the
secure device tree was rebuilt on the upstream `stm32mp135f-dk.dts` from OP-TEE
OS 4.3.0 and the fork-only nodes were dropped.

| Node | What it does in the fork | Upstream equivalent |
|------|--------------------------|---------------------|
| `&etzpc` with `st,decprot` | Peripheral security access control | Hardcoded in `core/drivers/stm32_etzpc.c` |
| `&tzc400` | TZC400 memory firewall | Hardcoded in platform C code |
| `&scmi_regu` with `VOLTD_SCMI_*` | SCMI voltage domain mapping | Static defaults in the SCMI server |
| `&pwr_regulators` suspend modes | `system_suspend_supported_soc_modes` | Upstream takes only `vdd-supply` and `vdd_3v3_usbfs-supply` |

The resulting file is `stm32mp135d-myd-yf135-optee.dts`.

## Kernel configuration: multi_v7_defconfig base

Neither ST nor upstream ships an `stm32mp135_defconfig`. This repository uses
`multi_v7_defconfig` as the base, which matches ST's own approach, then enables
the board-relevant options through `make linux-menuconfig` and saves the result
to `board/myd-yf135/linux.config`.

## Flash layout: spi-nand0 rather than nand0

On STM32MP15x boards, `nand0` is the IP name for raw FMC-attached NAND.
Configurations derived from those boards use `nand0` accordingly. On this board
the NAND is attached over QSPI and enumerates as `spi-nand0` in U-Boot, so
`flashlayout.tsv` and the device tree partitions use `spi-nand0`.

## Firmware update: BL2 walk instead of PSA FWU

A natural way to add A/B firmware recovery would be PSA Firmware Update (FWU),
which both TF-A and U-Boot support in part. This project chose a different
mechanism, a BL2 fallback walk to a factory FIP plus a U-Boot version stamp,
because the upstream FWU path does not yet meet the no-patches goal:

- The TF-A NAND FIP-B offset is hardcoded, so the A/B layout used here would
  require an upstream change.
- The U-Boot `fwu` command is read-only. The write-side library functions exist
  but are reachable only through the EFI capsule path, not from an environment
  script, so accepting or switching a slot would require authoring a new
  subcommand.
- A first boot against blank FWU metadata panics TF-A, so the metadata would
  have to be pre-staged with `mkfwumdata` during the build.

The mechanism actually used is described in
[Firmware update and fallback](Boot-Chain#firmware-update-and-fallback). FWU may
be revisited if this approach proves insufficient.
