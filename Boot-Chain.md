# Boot Chain

## Boot sequence

```
ROM -> TF-A BL2 (fsbl1/fsbl2) -> FIP -> OP-TEE (BL32) -> U-Boot (BL33) -> Linux
```

TF-A produces the following artifacts:

- `*.stm32`: raw BL2, written to `fsbl1` and `fsbl2`.
- `fip.bin`: FIP containing BL32 and BL33, written to `fip-active` and `fip-factory`.

## Firmware update and fallback

The boot chain provides A/B recovery for both the firmware (the FIP) and the root filesystem without relying on PSA Firmware Update (FWU) metadata. This keeps every component on its upstream release, since the upstream FWU path would require out-of-tree patches to TF-A and U-Boot. For the reasoning behind this choice, refer to the [Differences](Differences#firmware-update-bl2-walk-instead-of-psa-fwu) page.

The mechanism has three parts:

- BL2 normally loads the FIP from `fip-active`. When that load fails, BL2 walks forward in 128 KB steps across the FIP window and falls back to the `fip-factory` copy. The factory copy is normally immutable, so a corrupt or interrupted firmware update still leaves a bootable image. RAUC manages `fip-active` as a raw bootloader slot.
- U-Boot iterates a boot order of slot A, then slot B, then the factory root filesystem. Each A/B slot carries a retry counter that is decremented before an attempt and reset by `rauc-mark-good` after a healthy boot. If the factory root filesystem also fails, U-Boot runs `stm32prog usb 0`, so the board enumerates as a USB DFU target for recovery without any change to the BOOT pins.
- Because there is no FWU metadata to report which firmware slot booted, the running U-Boot version is stamped from `git describe` at build time and recorded both in the U-Boot environment and in `/etc/firmware/expected-bl33-version` on the root filesystem. At boot, `report-boot-state.service` compares the two and writes a verdict to `/run/boot-state`, where a companion application can detect that the device fell back to factory firmware and offer a repair.

## Device tree

All DTS files live in `board/myd-yf135/dts/` and are passed to each firmware component via `BR2_*_CUSTOM_DTS_PATH`. Nothing is patched into upstream source.

| File | Used by |
|------|---------|
| `stm32mp135d-myd-yf135.dts` | Linux, U-Boot |
| `stm32mp135d-myd-yf135-u-boot.dtsi` | U-Boot additions |
| `stm32mp135d-myd-yf135-tf-a.dts` / `.dtsi` | TF-A BL2 |
| `stm32mp135d-myd-yf135-tf-a-fw-config.dts` | BL32/BL33 load addresses |
| `stm32mp135d-myd-yf135-optee.dts` | OP-TEE secure peripherals |

Due to a recent refactoring of the kernel ST device tree sources, a special build step is needed to inject DTS files into the build via `external.mk`. This may be fixed in a future Buildroot release.

### Key board-specific pin fix

The upstream `qspi_bk1_pins_a` definition has wrong IO2 and IO3 pins for this board:

| Signal | Upstream | MYD-YF135 |
|--------|----------|-----------|
| `QSPI_BK1_IO2` | PD11 (AF9) | PD7 (AF11) |
| `QSPI_BK1_IO3` | PH7 (AF13) | PD13 (AF9) |

This is fixed via `qspi_bk1_pins_b` defined in the board DTS.

## NAND parameters and OTP

The correct OTP fuse parameters are crucial for booting with the upstream bootloader. The vendor BSP hardcodes the NAND parameters, bypassing OTP entirely, so incorrect fuse values may be set from the factory.

The Micron MT29F2G01ABAGDWB on this SOM is a 2-plane SPI-NAND. The correct OTP value is `0x80424000`.

Bit breakdown (from `plat/st/stm32mp1/stm32mp1_def.h`):

| Bits | Field | Value | Meaning |
|------|-------|-------|---------|
| 31 | NAND_PARAM_STORED_IN_OTP | 1 | Parameters from OTP |
| 30-29 | page_size | 00 | 2 KB pages |
| 28-27 | block_size | 00 | 64 pages/block (128 KB) |
| 26-19 | block_nb | 0x08 | 2048 blocks (8 x 256) |
| 18 | width | 0 | 8-bit bus |
| 17-15 | ECC | 100 | On-die ECC |
| 14 | nb_planes | 1 | 2 planes |

If the board was previously programmed with a value missing bit 14 (for example `0x80420000`), it is possible to re-burn from U-Boot. Be aware that OTP bits are one-way:

```
STM32MP> fuse prog 0 9 0x00004000
STM32MP> fuse sense 0 9
```

The `fuse sense` command should show `80424000`.

TF-A's `spi_nand_read_from_cache()` already has plane-select bit logic; it activates automatically when `nb_planes > 1` is set via OTP. If this is set incorrectly, data spanning planes will be read as corrupt. This can result in a situation where first-stage bootloaders appear to work until they load a page large enough to span planes.

For details on how this differs from the vendor implementation, see [Differences](Differences#nand-geometry-otp-fuse-instead-of-a-hardcoded-table).
